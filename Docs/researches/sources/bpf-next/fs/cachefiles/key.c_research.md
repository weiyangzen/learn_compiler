# Research: sources/bpf-next/fs/cachefiles/key.c

Source group: `group-003551-b237bf66ab3b`
Grouped report: `Docs/researches/groups/group-003551-b237bf66ab3b_research.md`

## `sources/bpf-next/fs/cachefiles/key.c`
- **Purpose:** Encodes FS-Cache cookie keys into filesystem-safe path component names.
- **Important symbols:** `cachefiles_cook_key()`, helper `how_many_hex_digits()`, encoding tables `cachefiles_charmap` and `cachefiles_filecharmap`.
- **Dependencies:** Cookie key bytes from FS-Cache; Linux naming limits (`NAME_MAX`).
- **Integration role:** Produces `object->d_name`, the stable filename used by `namei.c` lookup/create/commit flows.
- **Risks:** Multiple encodings exist: direct ASCII (`D...`), 32-bit chunk hex (`S...`/`T...`), and a custom base64-like scheme (`E<padding>...`). Correctness depends on deterministic encoding and safe length handling.
- **Study notes:** Understand the three encodings and why they are chosen: printable filenames are preferred, otherwise the shortest safe reversible representation.
