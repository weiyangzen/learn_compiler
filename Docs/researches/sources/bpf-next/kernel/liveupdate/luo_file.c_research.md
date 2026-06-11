# Research: sources/bpf-next/kernel/liveupdate/luo_file.c

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/liveupdate/luo_file.c`
- Purpose/integration: file preservation engine for LUO sessions. Matches files to registered handlers, tracks preserved file instances, serializes/deserializes per-file metadata, and coordinates handler lifecycle callbacks across preserve/freeze/retrieve/finish phases.
- Key symbols/deps: global handler list `luo_file_handler_list`, xarray `luo_preserved_files`, per-file runtime struct `struct luo_file`; main APIs `luo_preserve_file()`, `luo_file_unpreserve_files()`, `luo_file_freeze()`, `luo_retrieve_file()`, `luo_file_finish()`, `luo_file_deserialize()`, plus handler registration functions. Integrates with FLBs through `luo_flb_file_*`.
- Risks/study notes: token uniqueness is session-local, while xarray uniqueness is handler-defined via `get_id()` or `struct file *`; that dual identity model matters. Deserialization/finish failure strategy is intentionally leak-on-failure instead of rollback. Freeze/unfreeze ordering is FIFO on freeze and reverse rollback on error.
