# Research: sources/binutils-gdb/gdb/bsd-kvm.c

Source group: `group-000286-d3fa1d908dcc`
Grouped report: `Docs/researches/groups/group-000286-d3fa1d908dcc_research.md`

## `sources/binutils-gdb/gdb/bsd-kvm.c`
- Purpose: Implements a GDB target backed by BSD `libkvm`, allowing debugging against kernel memory images or live kernel memory.
- Important symbols/configuration:
  - Global state: `bsd_kvm_corefile`, `core_kd`, `bsd_kvm_paddr`, `bsd_kvm_supply_pcb`, `bsd_kvm_ptid`.
  - `bsd_kvm_target` derives from `process_stratum_target` and implements `close`, `fetch_registers`, `xfer_partial`, `files_info`, `thread_alive`, and `pid_to_str`.
  - `bsd_kvm_target_open` opens the kernel/core pair via `kvm_openfiles`, installs the target, creates a synthetic thread, fetches registers, and prints the selected frame.
  - `fetch_registers` resolves the PCB from one of: explicit `bsd_kvm_paddr`, `_dumppcb`, `_proc0paddr`, or `_thread0` (FreeBSD-style) and delegates register reconstruction to arch-specific `bsd_kvm_supply_pcb`.
  - CLI helpers `kvm proc` and `kvm pcb` let the user set context explicitly.
- Dependencies:
  - Uses `libkvm`, `nlist`, BSD kernel structs (`pcb`, `proc`, `thread`, maybe `lwp`), and standard GDB target/thread/frame infrastructure.
  - Requires an architecture-specific PCB decoder supplied through `bsd_kvm_add_target`.
- Integration role:
  - Bridges BSD kernel crash/live-memory access into the normal target stack, exposing memory/register access through GDB’s target API.
  - Relies on external arch code to turn a kernel PCB snapshot into register values.
- Risks:
  - Heavy use of global mutable state means only one effective kvm session/context is modeled.
  - Symbol-name probing (`_dumppcb`, `_proc0paddr`, `_thread0`) is ABI/version-sensitive.
  - `thread_alive` always returns `true`; thread/process modeling is intentionally minimal.
  - Memory/register fetch failures become hard errors; there is little graceful degradation.
- Study notes:
  - The real architecture hook is `bsd_kvm_supply_pcb`; without that, the target can open memory but not reconstruct registers.
  - Context switching is synthetic: GDB treats kernel memory as one pseudo-thread (`<kvm>`), not as enumerated live kernel tasks.
