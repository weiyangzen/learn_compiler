# Research: sources/bcc/examples/cpp/KModRetExample.cc

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/examples/cpp/KModRetExample.cc`
- Purpose: example of `BPF_MODIFY_RETURN`/kfunc modify-ret behavior and a non-modifying security hook attachment.
- Important symbols/deps: BPF arrays `target_pid`, `fname_table`, `count`; `KMOD_RET(__x64_sys_openat, ...)` forces `-EINVAL` for the target process and captures filename; `KMOD_RET(security_file_open, ...)` counts calls without modifying return; userspace loads with `BPF_F_SLEEPABLE` where needed and validates observed effects.
- Integration/risk/study: strongly kernel-ABI/version dependent and x86_64-specific; the study value is in contrasting “modify return” versus “observe-only” semantics with the same attachment mechanism.
