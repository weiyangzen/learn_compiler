# Research: sources/bpf-next/kernel/liveupdate/luo_flb.c

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/liveupdate/luo_flb.c`
- Purpose/integration: manages shared File-Lifecycle-Bound global state used by multiple preserved files/handlers, with reference-counted preserve/retrieve/finish semantics.
- Key symbols/deps: `struct luo_flb_private` access via `luo_flb_get_private()`, global registry `luo_flb_global`, per-handler dependency links `struct luo_flb_link`, outward APIs `liveupdate_register_flb()`, `liveupdate_unregister_flb()`, `liveupdate_flb_get_incoming()/get_outgoing()`, and lifecycle helpers `luo_flb_file_preserve/unpreserve/finish()`. FDT serialization setup comes from `luo_flb_setup_outgoing/incoming()` and `luo_flb_serialize()`.
- Risks/study notes: per-FLB lazy private init plus dual incoming/outgoing mutexes are central. Shared-state correctness depends on exact first-user/last-user transitions. Retrieval is demand-driven in the new kernel, so missing compatible strings or module availability can stall later finish paths.
