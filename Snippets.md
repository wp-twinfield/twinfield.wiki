## Hierarchies

```php
<?php

$hierarchies_service = $client->get_service( 'hierarchies' );

$load_response = $hierarchies_service->get_hierarchy( '750_ALURE' );

$hierarchy = $load_response->get_hierarchy();

$rii = new \RecursiveIteratorIterator( $hierarchy, \RecursiveIteratorIterator::SELF_FIRST );

$deepest = 0;

foreach ( $rii as $key => $value ) {
	$deepest = \max( $deepest, $rii->getDepth() );
}

```
