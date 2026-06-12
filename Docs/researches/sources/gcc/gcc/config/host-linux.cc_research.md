# Research: sources/gcc/gcc/config/host-linux.cc

## Purpose
This file implements Linux host hooks for precompiled-header placement and reuse. Its main concern is Linux address randomization, which makes PCH address stability harder and forces heuristics around preferred address selection and fallback copying.

## Important APIs/data structures
The two hook helpers are `linux_gt_pch_get_address` and `linux_gt_pch_use_address`. Important constants are the many architecture-specific `TRY_EMPTY_VM_SPACE` definitions and the fixed 32 MiB temporary buffer size used when randomization is enabled. The file also exports `host_hooks`.

## Control flow
`linux_gt_pch_get_address` first tries to mmap the PCH privately at a likely address, unmaps it, and returns immediately if that exact address was granted. If not, it reads `/proc/sys/kernel/randomize_va_space` or the older `/proc/sys/kernel/exec-shield-randomize` to determine whether ASLR-like randomization is active. Without randomization it accepts the kernel-chosen address; with randomization it perturbs the mapping sequence by reserving a buffer, remapping the PCH, and returning that second candidate. `linux_gt_pch_use_address` first tries a private file mapping at `base`, then falls back to anonymous mapping plus `lseek`/`read` copy-in.

## Dependencies
Dependencies include GCC host-hook infrastructure, Linux `/proc` sysctl files, architecture predefines, and POSIX memory-mapping and file APIs.

## Integration points
This file plugs into GCC’s generic PCH load/store flow via host hooks. It also indirectly depends on kernel VM policy, because the chosen address must be reproducible enough for GCC’s limited PCH relocation model.

## Risks
The logic is tightly coupled to Linux VM behavior and old/new sysctl names. Kernel policy changes, containerized `/proc` restrictions, or new architectures can reduce the usefulness of the address heuristic. The anonymous-copy fallback preserves correctness but can reduce performance and complicate debugging if direct mapping silently stops working.

## Test/build signals
Build signals include successful compilation across the supported host architectures listed in the `TRY_EMPTY_VM_SPACE` table. Useful runtime signals are Linux bootstrap/PCH tests with ASLR both enabled and disabled, plus stress cases that force the anonymous-copy path.
