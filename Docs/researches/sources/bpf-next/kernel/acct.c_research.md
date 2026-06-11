# Research: sources/bpf-next/kernel/acct.c

Source group: `group-003897-e4dd596e4a79`
Grouped report: `Docs/researches/groups/group-003897-e4dd596e4a79_research.md`

## `sources/bpf-next/kernel/acct.c`
- Purpose: BSD process accounting implementation, including sysctl tuning, enabling/disabling via `acct(2)`, namespace-scoped accounting targets, and per-exit record generation/writing.
- Important symbols/config: `acct_parm[3]` drives suspend/resume thresholds and recheck interval; `struct bsd_acct_struct` holds pin, file, namespace, work item, completion, active state, and staged `acct_t`. `acct_on()` installs a new accounting file; `SYSCALL_DEFINE1(acct)` toggles accounting; `acct_collect()` accumulates process stats; `acct_process()` walks namespace ancestry to emit records. `CONFIG_SYSCTL` gates `/proc/sys/kernel/acct`.
- Dependencies: file/path APIs, fs pinning, PID namespaces, workqueues, task CPU accounting, VM/VMA iteration, credentials scoping, and the `acct.h` on-disk record format/version macros.
- Integration role: activated from the `acct` syscall and consumed on task exit paths through `acct_collect()` and `acct_process()`. Namespace chaining means an exiting task can emit to multiple ancestor namespaces with active accounting.
- Risks: concurrency around namespace `bacct` replacement is careful but nontrivial (`acct_get()`, RCU, `count`, mutex revalidation). Write path intentionally ignores some failures and skips writes on frozen filesystems. Record format encoding (`encode_comp_t`, `encode_comp2_t`, `encode_float`) is ABI-sensitive.
- Study notes: read `fill_ac()` closely; it stages the whole record under the accounting mutex before writeback, and version-dependent field layout changes matter for compatibility.
