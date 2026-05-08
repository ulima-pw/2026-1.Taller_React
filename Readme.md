# Taller de React

## Ejercicio 0 - Preparación de React con TailwindCSS

Ver [https://tailwindcss.com/docs/installation/using-vite](https://tailwindcss.com/docs/installation/using-vite)

## Ejercicio 1 - Introducción a JSX y Componentes

**Concepto:** Entender que la interfaz se divide en piezas reutilizables y que JSX permite escribir una estructura similar a HTML dentro de JavaScript.

### Ejercicio: Crear una "Tarjeta de Perfil de Usuario" estática.

El estudiante debe crear un componente funcional llamado UserProfile que renderice un div con un h2 para el nombre, un p para la biografía y una etiqueta img.

Tomar en cuenta:  

- Los componentes deben empezar con Mayúscula
- El class de HTML pasa a ser className.

```html
<div class="bg-white rounded-xl shadow-md overflow-hidden p-6 mb-4 border border-gray-200">
    <div class="flex items-center space-x-4">
        <img class="h-16 w-16 rounded-full object-cover" src="https://via.placeholder.com/150" alt="Avatar">
        <div>
            <h2 class="text-xl font-bold text-gray-800">Nombre del Usuario</h2>
            <p class="text-sm text-blue-600 font-medium">Ingeniero de Sistemas</p>
        </div>
    </div>
    <p class="mt-4 text-gray-600 italic text-sm">
        "Apasionado por la arquitectura de software y el desarrollo frontend."
    </p>
</div>
```

## Ejercicio 2 - Comunicación con Props

**Concepto:** Aprender a pasar información de un componente padre a un hijo, estableciendo un flujo de datos unidireccional.

### Ejercicio: Transformar la tarjeta anterior en una plantilla dinámica.

Tarea: Crear un componente App (padre) que llame a UserProfile (hijo) tres veces, pasando diferentes nombres y profesiones a través de atributos (props).

Tomar en cuenta:

- Debe desestructurar las props en los argumentos de la función: function UserProfile({ name, job }).

## Ejercicio 3 - Manejo de Estado con useState

**Concepto:** Entender que React reacciona a los cambios de datos. Si una variable cambia, el componente se vuelve a renderizar.

### Ejercicio: Un "Contador de Likes" dentro de la tarjeta de usuario.

Tarea: Añadir un botón dentro de UserProfile. Al hacer clic, debe incrementar un número mostrado en pantalla.

Tomar en cuenta: 

- ¿Por qué una variable normal de JS no funciona para actualizar la UI y por qué necesitamos el hook useState?

```html
<div class="mt-6 flex items-center justify-between border-t pt-4">
    <div class="flex items-center text-red-500">
        <span class="font-bold mr-1">0</span> 
        <span class="text-xs uppercase">Likes</span>
    </div>
    <button class="bg-red-50 px-4 py-2 rounded-lg text-red-600 text-sm font-semibold hover:bg-red-100 transition">
        ❤️ Dar Like
    </button>
</div>
```

## Ejercicio 4 -  Formularios Gestionados (Controlled Components)

**Concepto:** Sincronizar el estado de React con el valor de los inputs del DOM.

### Ejercicio: Un formulario para "Agregar Comentario".

Tarea: Crear un input de texto y un botón. El texto escrito debe guardarse en una variable de estado en cada pulsación de tecla (onChange). Al hacer clic en "Enviar", el texto debe aparecer en una lista debajo del formulario.

Tomar en cuenta:

- Flujo unidireccional de los datos

```html
<div class="bg-white p-6 rounded-xl shadow-sm border border-gray-200 mt-6">
    <h3 class="text-lg font-semibold mb-4 text-gray-700">Agregar Comentario</h3>
    <form class="space-y-3">
        <input 
            type="text" 
            placeholder="Escribe algo interesante..." 
            class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 transition"
        >
        <button class="w-full bg-blue-600 text-white py-2 rounded-lg font-medium hover:bg-blue-700">
            Publicar
        </button>
    </form>
    
    <ul class="mt-4 space-y-2">
        <li class="text-sm bg-gray-50 p-2 rounded border-l-4 border-blue-500 text-gray-600">
            Ejemplo de comentario estático.
        </li>
    </ul>
</div>
```

### Ejercicio 5 - Navegación con React Router

**Concepto:** Crear una Single Page Application (SPA) donde cambiamos de vista sin recargar la página del navegador.

### Ejercicio: Un sistema con dos páginas.

Tarea: 1.  Configurar un BrowserRouter.
2.  Crear una ruta / que muestre el listado de usuarios.
3.  Crear una ruta /about que muestre información del curso.
4.  Implementar el componente <Link> para navegar entre ellas.

Punto clave: Diferenciar entre la navegación tradicional de HTML (<a href="...">) que recarga todo, y la navegación de React Router que solo intercambia componentes.

#### Main (Cascarón)

```html
<div class="min-h-screen bg-gray-50">
    <nav class="bg-indigo-600 text-white shadow-lg p-4">
        <div class="max-w-5xl mx-auto flex justify-between items-center">
            <h1 class="text-xl font-bold tracking-tight">Ingeniería Dashboard</h1>
            <div class="space-x-4">
                <a href="#" class="px-3 py-2 rounded-md bg-indigo-700 text-sm font-medium">Usuarios</a>
                <a href="#" class="px-3 py-2 rounded-md hover:bg-indigo-500 text-sm font-medium transition">Acerca del Curso</a>
            </div>
        </div>
    </nav>

    <main class="max-w-5xl mx-auto p-6">
        <div id="route-content">
             </div>
    </main>
</div>
```

### / (Listado de Usuarios)

```html
<section>
    <div class="flex justify-between items-center mb-6">
        <h2 class="text-2xl font-bold text-gray-800">Directorio de Estudiantes</h2>
        <span class="bg-green-100 text-green-700 text-xs font-bold px-2.5 py-0.5 rounded-full">3 Activos</span>
    </div>

    <div class="grid gap-4">
        <div class="bg-white p-4 rounded-lg shadow-sm border border-gray-100 flex items-center justify-between">
            <div class="flex items-center space-x-4">
                <div class="w-10 h-10 bg-indigo-100 text-indigo-600 rounded-full flex items-center justify-center font-bold">
                    JD
                </div>
                <div>
                    <p class="text-sm font-semibold text-gray-900">Juan Delgado</p>
                    <p class="text-xs text-gray-500">Sistemas - 8vo Semestre</p>
                </div>
            </div>
            <button class="text-indigo-600 hover:text-indigo-800 text-sm font-medium">Ver perfil</button>
        </div>
        </div>
</section>
```

### /about (Información del curso)

```html
<section class="bg-white rounded-xl shadow-sm border border-gray-200 overflow-hidden">
    <div class="bg-indigo-50 p-8 border-b border-indigo-100 text-center">
        <h2 class="text-3xl font-extrabold text-indigo-900">Programación Web II</h2>
        <p class="text-indigo-600 mt-2">Facultad de Ingeniería de Sistemas</p>
    </div>
    
    <div class="p-8 space-y-6">
        <div>
            <h3 class="text-lg font-bold text-gray-800 mb-2">Objetivo del Módulo</h3>
            <p class="text-gray-600 leading-relaxed">
                Dominar el ecosistema de React para la creación de interfaces dinámicas y escalables, aplicando patrones de diseño modernos y gestión de rutas del lado del cliente.
            </p>
        </div>
        
        <div class="flex items-center space-x-2 text-sm text-gray-500 italic">
            <svg class="w-5 h-5 text-indigo-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
            </svg>
            <span>Versión del curso: 2024.1 - React 18+</span>
        </div>
    </div>
</section>
```

