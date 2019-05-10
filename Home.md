Bienvenido al taller básico de Angular

Conocer como funciona Angular es fundamental para comprender IONIC, 

Los temas se eligen por ser cosas comunes en muchas de las aplicaciones de IONIC
* Idea de los componentes de Angular
* Componentes hijos y padres
* Enviar información entre componentes
* Navegación mediante el RouterModule
* Módulos en Angular
* Servicios
* Consumo de APIS
* Formularios

**Crear un proyecto en angular**
Desde la terminal de comandos digitar:
ng new tallerangular

Al terminar deben:
* Ir a la carpeta del proyecto: cd tallerangular
* Abrir la carpeta del proyecto con el editor del proyecto (Visual studio code)
* ejecutar el proyecto con: ng serve -o 

El parámetro -o abre el navegador

Obtener bootstrap:

https://getbootstrap.com/docs/4.3/getting-started/introduction/

**Componentes:**
Los componentes son como el bloque básico de construcción en una aplicación Angular. Los componentes son definidos usando el decorador @component. Un componente tiene un selector, template, style y otras propiedades, usando el que especifican los metadatos requeridos para procesar el componente.

Crear un componente
ng generate component pages/about --spec=false 

Para conocer que acciones se van a ejecutar --dry-run
ng generate component pages/about --spec=false --dry-run

Crear un componente para registrar personas
ng generate component pages/registro --spec=false 

Crear un componente Home
ng generate component pages/home --spec=false 

**Rutas**

Las aplicaciones Angular se componen de un conjuntos de páginas enrutadas en el propio navegador. Por esto se conocen como SPA, Single Page Applications. Estas apps liberan al servidor de una parte del trabajo, reducen la cantidad de llamadas y mejoran la percepción de velocidad.

Se ce necesario para navegar en los componentes creados incorporarlos en el archivo de rutas.

Editar el archivo: app-routing.module.ts
Agregar las rutas de los componentes

const routes: Routes = [
  {
    path: 'home',
    component: HomeComponent
  }
];

**Menu y navegación**
Crear un componente para administrar el menu

ng g c components/menu

Editar el archivo menu.component.html y pegar un menu de Bootstrap: https://getbootstrap.com/docs/4.0/components/navbar/

**Servicios**

Se utilizan para escribir la lógica (Código) que puede ser compartido por cualquier componente de la aplicación, se usa generalmente para el consumo de datos desde una api o el back end de otro sistema.

Crear un servicio:
ng g s services/servicios --spec=false


// --spec==false se usa para no generar el archivo de pruebas

Abrir el archivo services/servicios.service.ts

Para usar servicios que consumen apis debe importarse el HttpClienteModule en el archivo app.module.ts

import {HttpClienteModule} from '@angular/common/http';
e incluirlo en los imports

Crear un componente movies para mostrar allí las películas que se van a consumir
ng generate component pages/movies --spec=false 
incluir la ruta en al archivo app-routing.modules.ts
Abrir el componente

Importar el html de una lista usando bootstrap
https://getbootstrap.com/docs/4.0/components/list-group/


**Formularios**
Importar un formulario desde: https://getbootstrap.com/docs/4.1/components/forms/

Importar: 
import { FormsModule } from '@angular/forms';
en el archivo app.module.ts

Consulte los helpers:
http://js.nicdn.de/bootstrap/formhelpers/docs/phone.html




