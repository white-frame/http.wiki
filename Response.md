The response handle Ajax and Browser reponse.
* Browser : Return views or redirections.
* Ajax : Return a [JSend](https://github.com/laracasts/flash) response

## General (Ajax & Browser)

### Status

Set the status of your response : 

* `$this->response()->success($message = null)`
* `$this->response()->fail($message = null)`
* `$this->response()->warning($message = null)`
* `$this->response()->error($message = null)`

##### What it does :
* **Browser** : Flash message type into a [Laracast/Flash](https://github.com/laracasts/flash) format (you can replace the MessageHandler).
* **Ajax** : Make a typed JSend response.

## Browser only

### View or redirect

* `$this->response()->view($view, array $bind = [])`
* `$this->response()->redirect($url)`


##### What it does :
* **Browser** : Return a view or a redirection.
* *Ajax : do nothing.*

## Ajax only

### Model, Collections

Return a `WhiteFrame\Helloquent` model or collection :

* `$this->response()->item(Model $model)`
* `$this->response()->collection(Collection $collection)`

##### What it does :
* **Ajax** : Convert models with associated transformer into the `data` JSEND response.
* *Browser : do nothing*

### Manual datas and metas

* `$this->response()->datas($datas)`
* `$this->response()->metas(array $metas)`

##### What it does :
* **Ajax** : Bring `datas` into the `data` or merge metas into the JSEND response.
* *Browser : do nothing*