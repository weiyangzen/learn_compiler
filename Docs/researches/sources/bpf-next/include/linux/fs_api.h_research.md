# Research: sources/bpf-next/include/linux/fs_api.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fs_api.h`
Purpose: compatibility shim that just includes `<linux/fs.h>`.
Key symbols/config: none beyond the include.
Dependencies/integration: used where code wants a stable filesystem API umbrella header.
Risks/study notes: no local semantics; follow into `fs.h` for anything substantive.
