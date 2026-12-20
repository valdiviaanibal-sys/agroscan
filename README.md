# AGROSCAN · Recepción de cajas (prueba)

App web de un solo archivo para recibir cajas de carne en terreno con el celular:

- Lee la etiqueta (foto, galería, cámara en vivo o código de 41 dígitos) y guarda el **peso exacto**.
- Controla **cajas repetidas**, muestra totales por marca, producto, peso y **proveedor**.
- **Vencimientos**: calcula la fecha desde la elaboración + vida útil configurada y ordena el despacho (FEFO).
- **Acceso** con administrador y operadores; solo el administrador corrige pesos (con registro de cambios).
- Exporta **Excel** (LECTURAS, RESUMEN, DUPLICADOS) para compartir por correo.

## Publicación
GitHub Pages: *Settings → Pages → Deploy from a branch → `main` / `(root)`*.
Dominio: https://agroscan.avaldiviai.cl (registro DNS CNAME `agroscan` → `valdiviaanibal-sys.github.io`).
Al abrirla en https se puede **instalar como app** y funciona sin internet.

## Importante
- Los datos quedan **solo en el teléfono** (localStorage / IndexedDB). No hay servidor todavía.
- El acceso con PIN es local: ordena quién hace qué, pero no reemplaza la autenticación de un servidor.
- Los logos de marcas y proveedores pertenecen a sus dueños.
