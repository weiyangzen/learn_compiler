# Research: sources/binutils-gdb/gdb/stubs/z80-stub.c

Source group: `group-000358-5d030df206c3`
Grouped report: `Docs/researches/groups/group-000358-5d030df206c3_research.md`

## `sources/binutils-gdb/gdb/stubs/z80-stub.c`
Purpose: configurable modern Z80-family GDB stub intended to be copied into a project, with optional support for software/hardware breakpoints, watchpoints, overlays, dedicated stack, trampoline resume, and memory-map reporting.

Important symbols/configuration:
- User-facing config macros at top: `DBG_SWBREAK`, `DBG_HWBREAK`, `DBG_WWATCH`, `DBG_MEMCPY`, `DBG_STACK_SIZE`, `DBG_PACKET_SIZE`, `DBG_USE_TRAMPOLINE`, `DBG_MEMORY_MAP`, etc.
- `state[NUMREGBYTES]`: serialized CPU register state, varying by target (`z80`, `z180`, `z80n`, `gbz80`, `ez80_z80`).
- Public entry points: `debug_swbreak`, `debug_hwbreak`, `debug_nmi`, `debug_int`, `debug_exception`, `debug_print`.
- `stub_main`, `process`, `do_process`: command loop and protocol dispatcher.
- `save_cpu_state`, `rest_cpu_state`: per-target naked asm state capture/restore.

Dependencies:
- Requires user-supplied `getDebugChar`/`putDebugChar`.
- Optional dependencies on user-provided breakpoint/watchpoint/memory-copy helpers depending on config.
- Assumes SDCC and specific codegen behavior; comments explicitly forbid `--peep-asm`.

Integration role:
- Designed as embeddable source, not just internal GDB tree code.
- Handles both classic hex packets and binary `X` writes; supports `qSupported`, `qXfer:memory-map:read`, `vCont`, and breakpoint/watchpoint negotiation when configured.
- Abstracts target-family differences with compile-time register layouts and restore logic.

Risks:
- Correctness is highly configuration-dependent; missing or inconsistent macros can silently change protocol capabilities.
- Memory access defaults to raw `memcpy`/direct access; overlay/banked-memory targets need `DBG_MEMCPY` and related hooks for correctness.
- Resume path is architecture/compiler sensitive, especially `DBG_USE_TRAMPOLINE` and ADL vs non-ADL ez80 modes.
- `DBG_PACKET_SIZE` must stay within stack budget; the file enforces a minimum but not holistic stack safety.

Study notes:
- Unlike the older stubs, this one is a reusable framework with feature gates rather than a fixed board stub.
- Start with the configuration block, then `stub_main`/`process`, then the target-specific save/restore asm; that is the fastest way to understand what is always present versus optional.
