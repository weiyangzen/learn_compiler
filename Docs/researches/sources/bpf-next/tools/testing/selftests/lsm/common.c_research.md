# Research: sources/bpf-next/tools/testing/selftests/lsm/common.c

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/lsm/common.c`
Purpose: helper implementation for reading proc/sysfs LSM state and estimating how many LSMs support proc attr interfaces.

Important symbols/configuration: `read_proc_attr()`, `read_sysfs_lsms()`, `attr_lsm_count()`; `PROCATTR` base path.

Dependencies: `/proc/self/attr/*`, `/sys/kernel/security/lsm`, libc allocation and file IO.

Integration role: provides oracle data to compare against syscall outputs in tests.

Risks: `attr_lsm_count()` leaks `names` buffer; substring counting is simplistic and limited to `selinux`, `smack`, `apparmor`; proc attr files may be absent or semantics may differ by kernel config.

Study notes: tests are intentionally grounded in user-visible proc/sysfs surfaces instead of hardcoding an expected module list.
