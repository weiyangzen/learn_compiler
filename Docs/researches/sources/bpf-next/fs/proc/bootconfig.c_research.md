# Research: sources/bpf-next/fs/proc/bootconfig.c

Source group: `group-003652-a4983298a27f`
Grouped report: `Docs/researches/groups/group-003652-a4983298a27f_research.md`

## `sources/bpf-next/fs/proc/bootconfig.c`
- Purpose: publishes parsed extra boot configuration as `/proc/bootconfig`.
- Important symbols: `copy_xbc_key_value_list()`, `boot_config_proc_show()`, `proc_boot_config_init()`, static buffer `saved_boot_config`.
- Dependencies: bootconfig parser/tree APIs (`xbc_*`), boot command line globals, proc single-file helpers.
- Integration role: converts bootconfig parse results into a stable proc text dump during init and stores a preformatted snapshot for later reads.
- Risks: init-time formatting logic must size the buffer correctly; quoting logic distinguishes embedded `"` by switching to `'`, which is simple but output-format sensitive.
- Study notes: `copy_xbc_key_value_list(NULL, 0)` is used as a sizing pass, then rerun to fill the allocated buffer. The function appends bootloader parameters only when extra options are present.
