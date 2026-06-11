# Research: sources/binutils-gdb/gdb/rs6000-aix-nat.c

Source group: `group-000349-e24019222531`
Grouped report: `Docs/researches/groups/group-000349-e24019222531_research.md`

## `sources/binutils-gdb/gdb/rs6000-aix-nat.c`
Purpose: AIX native target backend for RS/6000/PowerPC. It implements ptrace-based register and memory access, fork-event handling, architecture selection for launched inferiors, shared-library enumeration, and AIX-specific vector/VSX register fetch/store.

Important symbols/configuration:
- `rs6000_nat_target` subclasses `inf_ptrace_target` and overrides register fetch/store, memory/xfer, inferior creation, wait/fork flow, target description selection, and shared-library transfer.
- `ARCH64()` decides 32/64-bit behavior from live register size, gated by AIX `ld_info` support macros.
- `regmap` converts GDB PPC register numbers to AIX ptrace register ids and tags FP registers.
- `rs6000_ptrace32` / `rs6000_ptrace64` abstract AIX ptrace API differences.
- VMX/VSX support uses AIX thread context structures `__vmx_context_t` / `__vsx_context_t` plus `PTT_READ/WRITE_VEC/VSX`.
- Fork event correlation is handled via two pending PID lists and helper functions `aix_remember_*`, `has_my_aix_*_reported`, `find_my_aix_parent`.
- Shared-library transfer uses `PT_LDINFO` and converts ld-info blobs to XML through `rs6000_aix_ld_info_to_xml`.

Dependencies:
- Depends on AIX-specific headers and kernel interfaces: `ptrace`, `getthrds64`, `getprocs`, `sys/ldr.h`, `sys/context.h`, `procinfo.h`, and XCOFF/AIX loader support.
- Uses PPC register layout knowledge from `ppc-tdep.h` and AIX-specific tdesc globals.
- Integrates with generic child/ptrace target layers and GDB XML library reporting.

Integration role:
- This is the host-native execution layer, not generic PPC architecture code. It bridges live AIX processes to generic PPC `gdbarch` register layouts and shared-library discovery.
- It selects vector-capable target descriptions dynamically based on runtime `__power_vmx()` / `__power_vsx()` and 32/64-bit mode.

Risks:
- Heavy ABI/OS coupling: correctness depends on AIX ptrace semantics, thread APIs, and opaque system context structs.
- `ARCH64()` derives mode from current inferior architecture, so mismatches between live process state and selected `gdbarch` could cascade.
- Register fetch/store behavior differs subtly for 32-bit vs 64-bit GPR ptrace operations, especially write semantics.
- Fork event handling is heuristic and list-based because AIX may report parent/child in either order.
- Memory xfer does read-modify-write at word granularity; partial writes depend on correct alignment and endian-safe overlay.

Study notes:
- Start with `fetch_register`, `store_register`, and `regmap`; they show the core native register bridge.
- Then read `wait` and the pending-parent/child helpers to understand AIX fork event ordering issues.
- `xfer_shared_libraries` plus `rs6000_ptrace_ldinfo` show how AIX loader state becomes GDB’s shared-library XML view.
- `create_inferior` is notable because architecture selection is constrained by uncertainty around 32/64-bit executables and historical gdbarch behavior.
