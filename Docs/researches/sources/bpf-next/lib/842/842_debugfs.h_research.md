# Research: sources/bpf-next/lib/842/842_debugfs.h

Source group: `group-003956-8f5e4fa4ebed`
Grouped report: `Docs/researches/groups/group-003956-8f5e4fa4ebed_research.md`

## `sources/bpf-next/lib/842/842_debugfs.h`
- Purpose: small shared helper/header that adds optional debugfs counters for both compressor and decompressor modules.
- Important symbols: module parameter `template_counts`; global atomics `template_count[]`, `template_repeat_count`, `template_zeros_count`, `template_short_data_count`, `template_end_count`; `sw842_debugfs_create()` and `sw842_debugfs_remove()`.
- Dependencies: requires `linux/debugfs.h`, `OPS_MAX`, and `MODULE_NAME`. It assumes inclusion from a `.c` file that defines `MODULE_NAME` differently for compress vs decompress.
- Integration role: both 842 modules include this header and conditionally call the create/remove helpers from their module init/exit paths. Counters are incremented inline in the codec fast paths.
- Risks/study notes: this header defines storage, not just declarations, so it is meant for one translation unit per module and would be unsafe to include broadly. Counter exposure depends on `debugfs_initialized()` and `CONFIG_DEBUG_FS` runtime availability.
