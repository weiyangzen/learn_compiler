# Research: sources/bpf-next/drivers/misc/lkdtm/core.c

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/lkdtm/core.c`
- Purpose: LKDTM core dispatcher. It enumerates crashpoints and crashtypes, exposes them through `debugfs/provoke-crash/*`, and optionally arms kprobes so a selected fault is triggered when a kernel symbol is hit.
- Important symbols/config: `struct crashpoint`, `crashpoints[]`, `crashtype_categories[]`, globals `lkdtm_kprobe`, `lkdtm_crashpoint`, `lkdtm_crashtype`; module params `recur_count`, `cpoint_name`, `cpoint_type`, `cpoint_count`; `CONFIG_KPROBES` changes write behavior from direct execution to probe registration.
- Dependencies: category providers declared in `lkdtm.h`; `debugfs`, `kprobes`, module-param plumbing, and kernel cmdline parsing when built-in (`!MODULE`).
- Integration role: central registry tying category-specific test files into one module; initializes category subsystems (`bugs`, `perms`, `usercopy`, `heap`), creates trigger files, and manages lifecycle/cleanup.
- Risks: global mutable state means only one kprobe-backed crashpoint is active at a time; `lkdtm_do_action()` intentionally executes dangerous tests immediately for `DIRECT`; built-in cmdline parsing only supports boolean lookup helpers, not full parameter validation.
- Study notes: `find_crashtype()` walks category arrays linearly; `lkdtm_kprobe_handler()` decrements `crash_count` under spinlock and rearms from `cpoint_count`; debugfs write path accepts a crash type name as file content.
