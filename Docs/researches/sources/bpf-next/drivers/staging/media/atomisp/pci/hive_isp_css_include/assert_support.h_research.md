# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/assert_support.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/assert_support.h`
Defines compile-time assertion helpers plus runtime `assert()` mapped to `BUG()`, with legacy `OP___assert` support outside pipe generation. It is cross-cutting infrastructure; the key study note is that assertion failure is fatal kernel behavior, not a recoverable debug check.
