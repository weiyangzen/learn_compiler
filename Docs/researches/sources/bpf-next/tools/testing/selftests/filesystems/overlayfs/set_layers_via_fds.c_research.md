# Research: sources/bpf-next/tools/testing/selftests/filesystems/overlayfs/set_layers_via_fds.c

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/overlayfs/set_layers_via_fds.c`
Purpose: exhaustive overlayfs configuration tests for setting layers via file descriptors rather than string paths, including many-layer, `O_PATH`, detached-mount, and `override_creds` scenarios.

Important symbols/configuration: fixture manages `/set_layers_via_fds` and `/set_layers_via_fds_tmpfs`; `sys_fsconfig(..., FSCONFIG_SET_FD, ...)` is the core API under test; notable cases are `set_500_layers_via_fds`, `set_override_creds`, `set_override_creds_invalid`, `set_override_creds_nomknod`, and detached-mount layer assembly using `open_tree()` clones.

Dependencies: `kselftest_harness.h`, `../../pidfd/pidfd.h`, `../utils.h`, `../wrappers.h`, `log.h`. Uses userns switching helpers, pidfds, `open_tree`, `move_mount`, `fsopen` APIs.

Integration role: validates modern overlayfs mount API ABI, especially fd-based layer specification and security credential semantics.

Risks: heavy reliance on kernel features and overlayfs option syntax shown in `/proc/self/mountinfo`; tests use hardcoded mountpoints under `/tmp`/`/set_layers_via_fds*`. `set_override_creds_invalid` is subtle: it proves an fs context cannot be modified from the wrong user namespace, using a duplicated predictable fd number across namespaces.

Study notes: key invariant is that plain `"lowerdir"` via `SET_FD` is rejected while repeated `"lowerdir+"`/`"datadir+"` is accepted. Detached-mount tests show overlayfs accepts cloned mount FDs as layers, not just opened directories.
