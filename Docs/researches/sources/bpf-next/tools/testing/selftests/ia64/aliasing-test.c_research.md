# Research: sources/bpf-next/tools/testing/selftests/ia64/aliasing-test.c

Source group: `group-004620-5efbfa558eab`
Grouped report: `Docs/researches/groups/group-004620-5efbfa558eab_research.md`

## `sources/bpf-next/tools/testing/selftests/ia64/aliasing-test.c`
- Purpose: stress historical IA-64 `/dev/mem`, PCI legacy memory, and ROM access cases that used to trigger machine checks or aliasing issues.
- Important symbols: `map_mem()` opens and mmaps regions, optionally touches each word; `scan_tree()` recursively finds matching files and applies `map_mem()`; `read_rom()` enables PCI ROM access and reads it; `scan_rom()` recurses for ROM files; `main()` runs a fixed sequence over `/dev/mem`, `/sys/class/pci_bus`, `/sys/devices`, and `/proc/bus/pci`.
- Return semantics: `map_mem()` returns `0` for accessible mappings, positive for non-mappable-but-not-fatal, negative for access/setup failures; callers print PASS/FAIL based on that distinction.
- Dependencies: POSIX file/mmap APIs, `linux/pci.h` for `PCIIOC_MMAP_IS_MEM`, and legacy kernel interfaces like `/proc/bus/pci` and `legacy_mem`.
- Integration role: architecture-specific smoke test for dangerous low-level memory-mapping paths rather than a unit test with isolated fixtures.
- Risks: hardware- and privilege-sensitive; uses GNU-style pointer arithmetic on `void *` (`addr + length`); failure paths can leak allocations/dir entries because recursion returns early; a “PASS” can still mean “not readable/mappable” as long as the kernel stayed alive.
- Study notes: the file is about crash avoidance and access semantics, not correctness of returned contents.
