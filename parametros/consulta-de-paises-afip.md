---
description: >-
  Consulta desde la API de facturación electrónica de TusFacturas.app, la lista
  de paises definidos por ARCA
---

# Consulta de Países en ARCA

### Parámetros: Consulta de países&#x20;

Éste método devuelve la lista de países tal como la publica ARCA. Se utiliza en los comprobantes tipo "E" para completar los campos `pais_comprobante_id` y `pais_destino_id`&#x20;

{% hint style="success" %}
<mark style="color:green;">`POST`</mark>    `https://www.tusfacturas.app/app/api/v2/tablas_referencia/`<mark style="color:purple;">**`paises`**</mark>
{% endhint %}

{% hint style="info" %}
🪙 **Consumo de créditos:** `1 request =  1 llamada`\
Los requests se cuentan individualmente por cada método utilizado. [¿Cómo se calculan?](https://ayuda.tusfacturas.app/es/articles/11679150-api-que-contabiliza-como-un-request-en-tusfacturasapp)
{% endhint %}

#### Request Body

| Name      | Type   | Description                 |
| --------- | ------ | --------------------------- |
| apikey    | string | Tus credenciales de acceso  |
| apitoken  | string | Tus credenciales de acceso  |
| usertoken | string | Tus credenciales de acceso. |

#### Estructura del JSON a enviar

{% code title="JSON" %}
```
{
	"usertoken": "xxxx",
	"apikey": "xxx",
	"apitoken": "xxxx"
}
```
{% endcode %}

#### Estructura del JSON de respuesta

```
{
	"error": "N",
	"errores": [
		""
	],
	"items": [
		{
			"id": 250,
			"descripcion": "AAE Tierra del Fuego - ARGENTINA"
		},
]}		
```
