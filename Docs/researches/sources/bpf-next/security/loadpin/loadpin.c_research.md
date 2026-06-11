# Research: sources/bpf-next/security/loadpin/loadpin.c

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/loadpin/loadpin.c`
Purpose: implements the LoadPin LSM that pins kernel file reads to the first filesystem used, with optional dm-verity trust exceptions. Important symbols: load reporting (`report_load()`, `report_writable()`), policy state (`enforce`, `ignore_read_file_id`, `pinned_root`, `loadpin_root_writable`), core checks (`loadpin_check()`, `loadpin_read_file()`, `loadpin_load_data()`), boot/config parsing (`parse_exclude()`, sysctl handler), unmount handling (`loadpin_sb_free_security()`), LSM init/hook registration, and verity support (`read_trusted_verity_root_digests()`, `dm_verity_ioctl()`, securityfs init). Dependencies: kernel read-file hooks, block/superblock APIs, dm-verity helper API, securityfs/sysctl/module params, UAPI `loadpin.h`. Integration role: coarse-grained integrity gate for modules, firmware, and other kernel-loaded files. Risks/study notes: `pinned_root` can transition to `ERR_PTR(-EIO)` after unmount in enforcing mode, permanently denying further loads; verity digest loading is one-shot and any parse failure permanently disables retries.
