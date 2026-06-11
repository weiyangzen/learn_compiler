# Research: sources/babeltrace/include/babeltrace2-ctf-writer/event.h

Source group: `group-000001-6cdc80a75dca`
Grouped report: `Docs/researches/groups/group-000001-6cdc80a75dca_research.md`

## `sources/babeltrace/include/babeltrace2-ctf-writer/event.h`
Purpose: legacy event and event-class API for defining event schemas and manipulating event instances. Important symbols: `enum bt_ctf_event_class_log_level`, constructors `bt_ctf_event_create()` and `bt_ctf_event_class_create()`, payload/context/header setters/getters, class metadata setters/getters (`id`, `log_level`, `emf_uri`), payload-field-type inspection/modification, and compatibility `get/put()` inlines for both event and event class. Dependencies: `object.h`, `<stdint.h>`, plus opaque relations to streams, fields, and field types. Integration role: central legacy CTF writer layer connecting schemas to emitted events and streams. Risks/study notes: the API exposes many mutable setters on schema objects, so users need to understand freeze/finalization points elsewhere; event-class field-count/index APIs imply ordered struct-like payload modeling.
