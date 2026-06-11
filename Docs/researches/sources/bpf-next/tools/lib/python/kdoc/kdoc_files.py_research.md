# Research: sources/bpf-next/tools/lib/python/kdoc/kdoc_files.py

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/python/kdoc/kdoc_files.py`
High-level orchestration for kernel-doc processing across many files: recursive source discovery, parser/output configuration (`KdocConfig`), optional YAML test-file emission, export-symbol collection, and filtered message generation. It depends on `KernelDoc`, `OutputFormat`, transforms, and optional YAML helpers; risks include environment-driven behavior (`KBUILD_VERBOSE`, `KCFLAGS`, `SRCTREE`), cached state across files, and split responsibility between full parse and export-only passes.
