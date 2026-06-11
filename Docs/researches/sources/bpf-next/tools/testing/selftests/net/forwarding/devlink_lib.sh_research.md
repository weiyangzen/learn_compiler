# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/devlink_lib.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/devlink_lib.sh`
Shared helper library that discovers a PCI devlink device from `NETIFS`, enforces tool-feature prerequisites, and wraps devlink resource, shared-buffer, trap, trap-group, and policer operations with JSON parsing and save/restore state in `DEVLINK_ORIG`. It is infrastructure, not a standalone test; visible risks include a broken `devlink_trap_group_get()` signature/use of undeclared `trap_name`, and a misleading error message in `devlink_resource_size_set()` that references `$size` instead of `$new_size`.
