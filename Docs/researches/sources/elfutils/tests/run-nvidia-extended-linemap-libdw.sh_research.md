# Research: sources/elfutils/tests/run-nvidia-extended-linemap-libdw.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-nvidia-extended-linemap-libdw.sh`
Purpose: validates libdw handling of NVIDIA/CUDA extended line maps with inline context stacks.

Important symbols/configuration: `tests/nvidia_extended_linemap_libdw`; expected output lists raw addresses, source locations, and nested “inlined at” frames for `foo`, `bar`, and `_Z1aPiS_S_`.

Dependencies/integration: depends on CUDA-generated fixture `testfile_nvidia_linemap` and a specialized test binary. Integration role is nonstandard producer compatibility coverage.

Risks/study notes: highly producer-specific and likely brittle if NVIDIA encoding changes. The nested inline-context output is the key study target.
