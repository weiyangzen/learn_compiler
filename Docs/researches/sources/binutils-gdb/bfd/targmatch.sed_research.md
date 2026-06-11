# Research: sources/binutils-gdb/bfd/targmatch.sed

Source group: `group-000150-3cbcc062b091`
Grouped report: `Docs/researches/groups/group-000150-3cbcc062b091_research.md`

## `sources/binutils-gdb/bfd/targmatch.sed`
- Purpose: build-time `sed` script that extracts and transforms target-triplet mapping data into `targmatch.h`.
- Important transformations: drops everything outside the marked `START OF targmatch.h` / `END OF targmatch.h` region, preserves selected `#if/#endif`, strips most other preprocessor lines, flattens shell-style `|` alternations into `{ "triplet", NULL },` entries, and emits conditional vector bindings keyed by `targ_defvec=...`.
- Dependencies: expects a very specific input format, likely the relevant block from `config.bfd`; output is consumed by `targets.c` via `#include "targmatch.h"`.
- Integration role: this is purely tooling, but it directly shapes runtime target matching because `find_target` consults the generated table after exact-name lookup fails.
- Risks: brittle text processing; small upstream formatting changes in the source file can silently break generated mappings. The script relies on pattern-space/hold-space sequencing and sentinel rewrites like `KEEP #if`.
- Study notes: understanding this file is useful when target-triplet resolution looks wrong at runtime; the generated table is not handwritten, so bugs may originate in this transformation stage.
