# Research: sources/binutils-gdb/gdb/sparc64-tdep.c

Source group: `group-000357-302e6e1a06f5`
Grouped report: `Docs/researches/groups/group-000357-302e6e1a06f5_research.md`

## `sources/binutils-gdb/gdb/sparc64-tdep.c`
- Purpose: primary SPARC64 target-dependent implementation for GDB. It covers ADI support, register and pseudo-register modeling, frame unwinding, calling convention argument/return marshalling, ABI setup, and gregset/fpregset translation.
- Important symbols: ADI state lives in `adi_stat_t`, `sparc64_adi_info`, and `adi_proc_list`; command entry points are `adi_examine_command` and `adi_assign_command`. ABI/register machinery centers on `sparc64_register_type`, `sparc64_pseudo_register_read/write`, `sparc64_store_arguments`, `sparc64_return_value`, `sparc64_frame_unwind`, and `sparc64_init_abi`.
- Dependencies: broad GDB internals including regcache, frame APIs, DWARF CFI, target descriptions, auxv, CLI command registration, inferior `/proc` file I/O, and shared SPARC helpers from `sparc-tdep`.
- Integration role: this is the base SPARC64 architecture layer used by OS-specific files such as Solaris/FreeBSD/NetBSD tdep code; it also installs user-visible `adi` commands and address-bit normalization for tagged pointers.
- Risks: the file mixes multiple concerns, so regressions can cross CLI, unwinding, and ABI behavior. `sparc64_pseudo_register_write` ORs subfields into `%state` without clearing old bits first, so correctness depends on caller-provided values and prior register state. ADI support depends on Solaris-like `/proc/<pid>/adi/*` files and cached per-process state keyed by `inferior_ptid.pid()`.
- Study notes: read in three passes: ADI subsystem, ABI/register model, then regset supply/collect helpers. The floating-argument code and pseudo-register packing are the densest parts.
