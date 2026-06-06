# Ejercicio 1: Tabla no normalizada

## Preguntas para el aprendiz:
1. **¿Qué datos se repiten?**
   - Los datos de los clientes (como el correo y la ciudad de "Ana Torres") se repiten cada vez que hacen una nueva compra. También se repiten los nombres de los vendedores (como "Carlos").
2. **¿Qué columna tiene varios valores en una sola celda?**
   - La columna `productos`. Por ejemplo, en la primera venta hay "Mouse, Teclado, Monitor" todo agrupado. Esto viola la Primera Forma Normal (1FN) que exige atomicidad (un solo valor por celda).
3. **¿Qué pasa si un cliente cambia de correo?**
   - Habría que buscar y actualizar todas las filas donde aparezca ese cliente (anomalía de actualización). Si actualizamos una fila pero olvidamos otra, tendríamos correos distintos para la misma persona.
4. **¿Qué pasa si se elimina la única venta de un cliente?**
   - Se perderían por completo los datos de ese cliente (su correo y ciudad), ya que no existe una tabla independiente para guardarlos (anomalía de borrado).
5. **¿Se puede registrar un producto sin venta?**
   - No, porque para insertar algo en esta tabla a la fuerza debes crear una "venta". No hay un lugar independiente para guardar tu catálogo de productos (anomalía de inserción).
6. **¿Se puede registrar un vendedor sin venta?**
   - No, por la misma razón. Un vendedor solo puede existir en el sistema si aparece ligado a una venta registrada.
7. **¿Qué entidades reales aparecen en la tabla?**
   - Aparecen mezclados los conceptos de Cliente, Producto, Vendedor, Venta y los Detalles de la venta.

## Entidades esperadas (tablas en las que debería dividirse):
- Cliente
- Producto
- Vendedor
- Venta
- Detalle de venta
