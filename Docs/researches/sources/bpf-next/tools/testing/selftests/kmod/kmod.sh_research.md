# Research: sources/bpf-next/tools/testing/selftests/kmod/kmod.sh

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/kmod/kmod.sh`
- Purpose: stress and correctness test suite for the kernel module loader via a dedicated `test_kmod` driver and sysfs/proc knobs.
- Important symbols: large test registry `ALL_TESTS`, environment/default setup `allow_user_defaults()`, sysfs config writers `config_*`, result mapping `errno_name_to_val()`, individual tests `kmod_test_0001`..`0013`.
- Dependencies/config: requires root, `modprobe`, `kmod >= 20`, the `test_kmod` kernel module/sysfs directory, `/proc/sys/kernel/modprobe`, `/proc/modules`, `/sys/module/*/sections/*`, and optionally `capsh`.
- Integration role: orchestrates both `request_module()` and `get_fs_type()`-style autoload paths and visibility hardening checks through a purpose-built test driver.
- Risks: directly rewrites global kernel `modprobe` path and depends on restoring it via `trap`; many shell conditionals omit quoting. There is a visible syntax bug in `errno_val_to_name()` declaration: missing `{` after the function header would break parsing in a normal shell.
- Study notes: the core contract is sysfs-driven: configure a case, trigger it, read `test_result`, compare against expected errno.
