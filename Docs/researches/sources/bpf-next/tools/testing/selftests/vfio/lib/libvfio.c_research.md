# Research: sources/bpf-next/tools/testing/selftests/vfio/lib/libvfio.c

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/lib/libvfio.c`
Purpose: miscellaneous VFIO selftest utilities for BDF discovery and aligned virtual-address reservation. Important symbols: `is_bdf()`, command-line/environment fallback in `vfio_selftests_get_bdf[s]()`, and `mmap_reserve()` which overmaps then trims to achieve `(vaddr % align) == offset`. Integration role: shared CLI/setup glue used by nearly every VFIO test. Risks/study notes: on missing BDF it exits with `KSFT_SKIP`, so test binaries are intentionally self-describing rather than failing cryptically.
