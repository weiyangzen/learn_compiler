## `sources/binutils-gdb/gdb/stubs/i386-stub.c`
Purpose: 32-bit x86 remote GDB stub that installs exception handlers, snapshots CPU state into `registers[NUMREGS]`, speaks the classic remote serial protocol, and resumes execution via hand-written `iret` restoration.

Important symbols/configuration:
- `NUMREGS`, `NUMREGBYTES`, `enum regnames`: define the register file layout GDB sees.
- `SAVE_REGISTERS1/2`, `SAVE_ERRCODE`, `CHECK_FAULT`: inline asm macros that build trap handlers and special-case faulting memory accesses.
- `mem_fault_routine`, `mem_err`, `mem2hex`, `hex2mem`: controlled probing path for `m`/`M` packets.
- `set_debug_traps`, `breakpoint`, `_returnFromException`, `handle_exception`: main integration surface.

Dependencies:
- External target hooks: `putDebugChar`, `getDebugChar`, `exceptionHandler`.
- ABI dependence on exact 386 interrupt frame layout and segment-register conventions expected by GDB.

Integration role:
- Owns trap vectors 0/1/3/4/5/6/7/8/9/10/11/12/13/14/16.
- Switches to a private debugger stack (`remcomStack`) before packet processing.
- Bridges hardware faults and GDB remote packets (`g/G/P/m/M/c/s/k/?/d`).

Risks:
- File appears to contain a syntax error at `*ptr = '\0'` in `handle_exception` (missing semicolon in the visible text).
- Heavy inline asm and absolute symbol naming (`_registers`, `_mem_fault_routine`) make this compiler/assembler sensitive.
- `mem2hex`/`hex2mem` set `mem_fault_routine` but only clear it on the non-early-return path; fault exits leave cleanup implicit and worth verifying.
- `newPC` is assigned but unused.
- No bounds validation on register writes beyond packet parsing; protocol assumes trusted debugger.

Study notes:
- Compare this with other legacy `*-stub.c` files: same packet core, architecture-specific trap save/restore.
- Focus on how exception 13/11/14 route through `CHECK_FAULT` to turn page/protection faults during memory access into protocol `E03` instead of recursive debugger traps.

## `sources/binutils-gdb/gdb/stubs/ia64vms-stub.c`
Purpose: OpenVMS/IA-64 in-process GDB stub loaded before program start; handles VMS conditions, opens a TCP listener, exposes a subset of the remote protocol, and optionally integrates with pthread debug facilities.

Important symbols/configuration:
- `serv_port = 1234`: default listen port.
- `struct dbgext_control_block`, `dbgext_func`, `has_threads`: VMS/pthread debugger extension plumbing.
- `debug_flags[]`, `trace_init()`: runtime trace toggles via logical name `GDBSTUB$TRACE`.
- `struct ia64_all_regs`, `excp_regs`, `sel_regs`: reduced IA-64 register model used by the stub.
- `sock_init`, `one_command`, `handle_packet`, `send_pkt`: transport/protocol core.
- `excp_handler`, `do_debug`, `stub_start`: condition interception and startup path.
- `xfer_vector`: exported entry point object for VMS image startup.

Dependencies:
- Strongly tied to OpenVMS system services (`sys$qiow`, `sys$setexv`, `SYS$SETPRT_64`, `SYS$GET_UNWIND_ENTRY_INFO`, etc.).
- Depends on pthread debug symbols loaded dynamically from `PTHREAD$RTL` / `PTHREAD$DBGSHR`.
- Uses IA-64 machine builtins like `__getReg`, `__fc`, `__prober`, `__probew`.

Integration role:
- Installs itself as the primary exception vector with `sys$setexv`.
- Accepts GDB over TCP instead of UART.
- Supports thread enumeration/query packets and `qXfer:uib:read` unwind info transfer for IA-64 unwinding.

Risks:
- Explicitly partial: register modification and inferior calls are not fully implemented; `write_all_registers` only writes `ipsr`.
- Register support is selective; `g` only serializes general registers from `struct ia64_all_regs`, not the full architectural register space GDB may conceptually model.
- Thread support is complex and mixes two APIs (`dbgext` and `pthread_debug`); stale caches like `sel_regs_pthread` can hide coherence issues.
- Memory writes temporarily relax page protections and flush caches manually; correctness depends on VMS protection semantics.
- Transport parser is custom and packet handling is incomplete by design; unsupported packets silently degrade.

Study notes:
- This is much newer and materially different from the older stubs: network transport, OS loader integration, thread-awareness, and XML-ish/xfer extensions.
- Read `handle_q_packet` and `handle_packet` together; they define the practical remote feature surface more accurately than the file header comment.

## `sources/binutils-gdb/gdb/stubs/m32r-stub.c`
Purpose: M32R GDB stub with richer legacy remote support, including binary memory writes, CRC queries, trap-driven single-step emulation, and minimal syscall interception for semihosting-like stdout writes.

Important symbols/configuration:
- `NUMREGS 24`, `enum regnames`: M32R register map.
- `enum SYS_calls`: syscall numbers interpreted when exception vector `0` is used for simulated system calls.
- `stepping` context plus `prepare_to_step`, `finish_from_step`: software single-step support by patching instructions.
- `isShortBranch`, `isLongBranch`, `willBranch`, `branchDestination`, `branchSideEffects`: branch decoder/executor helpers.
- `stash_registers`, `cleanup_stash`, `restore_and_return`: assembly save/restore path.
- `qCRC` support via `crc32()` and binary `X` packet support via `bin2mem()`.

Dependencies:
- External hooks: `putDebugChar`, `getDebugChar`, `exceptionHandler`, and implicitly `getExceptionHandler`.
- Requires writable code memory for stepping/trap insertion.
- Depends on M32R instruction encoding details embedded in branch tables.

Integration role:
- Installs most vectors 0-16, uses a private debugger stack, and maps traps to remote protocol.
- Provides console-output packets (`O...`) through `gdb_putchar`/`gdb_write`.
- Handles a subset of target syscalls, especially `SYS_write` to stdout/stderr.

Risks:
- `mem_safe` lacks a final `return` for addresses beyond `BAD_RANGE_TWO_END`; visible code yields undefined behavior.
- Single-step emulation mutates target instructions in place; unsafe on ROM/flash and risky under concurrency/interrupts.
- `D` detach path is effectively stubbed out to `"OK"` without restoring saved vectors.
- Assembly/C synchronization around PSW/SPI/SPU/R15 is subtle; register writes must preserve stack mode invariants.

Study notes:
- This is the most instruction-semantic-heavy stub in the set; the branch analysis logic is the key architecture-specific part.
- Compare `prepare_to_step` against SH’s `doSStep`: both emulate step by patching future control-flow, but M32R also handles halfword slot alignment.

## `sources/binutils-gdb/gdb/stubs/m68k-stub.c`
Purpose: Motorola 68k remote stub that intercepts exceptions, builds/restores full CPU frames, optionally preserves 68881 FP state, and resumes through `rte` using cached exception-frame metadata.

Important symbols/configuration:
- `NUMREGBYTES 180`, `enum regnames`: wide register layout including FP registers/control.
- `Frame` / `gdbFrameStack` / `lastFrame`: linked cache of exception and FP-save frames.
- `SAVE_FP_REGS` / `RESTORE_FP_REGS`: optional 68881 support gated by `__HAVE_68881__`.
- `_catchException`, `_returnFromException`, `initializeRemcomErrorFrame`, `set_debug_traps`.
- `oldExceptionHook` / `exceptionHook`: chaining mechanism to let non-debug exceptions continue to prior handlers.

Dependencies:
- External hooks: `putDebugChar`, `getDebugChar`, `exceptionHandler`, `exceptionHook`.
- Architecture split between 68000 and 68020/68332 via different assembly entry paths and exception-frame sizing.
- Uses `setjmp`/`longjmp` for safe memory probe/write handling on bus errors.

Integration role:
- Replaces exception handlers for broad exception ranges, NMI/level-7, breakpoint trap #1, and FPU traps.
- Maintains enough original frame data to resume either user or supervisor mode correctly.
- Can hand control back to prior exception processing when `continue` resumes into a previously captured non-debug exception frame.

Risks:
- Frame bookkeeping is intricate and easy to corrupt; `lastFrame` and `gdbFrameStack` creep are explicitly mentioned.
- Memory read/write fault handling temporarily repoints vector 2 to `handle_buserror`, which is global and non-reentrant.
- `mem2hex`/`hex2mem` do raw accesses; safety depends entirely on the bus-error trap path.
- FP restore semantics rely on opaque `fsave/frestore` frame bytes stored out-of-band.

Study notes:
- The core design here is exception-frame preservation, not just register snapshotting.
- The comments explain the 68k vectoring model and why the handler reconstructs vector numbers from return addresses on 68000; that is the architectural key.

## `sources/binutils-gdb/gdb/stubs/sh-stub.c`
Purpose: Renesas SH stub combining remote protocol handling, SH-specific software single-step by trap insertion, vector-table/bootstrap setup for SH1/SH2, and on-chip serial I/O support.

Important symbols/configuration:
- `NUMREGBYTES 112`, `enum regnames`: register layout including performance counters/PLR slots.
- Instruction masks/opcodes (`BF_INSTR`, `BRA_INSTR`, `SSTEP_INSTR`, etc.) drive `doSStep`.
- `instrBuffer` / `stepped`: single-step patch bookkeeping.
- `vectable`: SH1/SH2 vector table image placed at VBR base.
- `INIT`, `BINIT`, `init_stack`, `stub_stack`: startup/runtime stack model.
- Serial register macros (`SMR1`, `SCR1`, `SSR1`, `RDR1`, `TDR1`) and `init_serial`.

Dependencies:
- Depends on SH exception model, VBR layout, and memory-mapped UART/board control registers.
- Uses `setjmp`/`longjmp` for bus-error recovery.
- Assumes optimization for inline-generated exception handlers, per header comment.

Integration role:
- Can act as early boot code (`BINIT`/`INIT`) and installs a full exception vector table on SH1/SH2.
- `handle_exception` dispatches either monitor mode or GDB mode based on `ingdbmode`.
- Uses serial channel 1 as the remote transport.

Risks:
- `doSStep` patches target instructions in place; correctness depends on writable instruction memory and no concurrent execution.
- Exception code generation is macro/inline-asm heavy and architecture-variant-sensitive.
- Bus-error suppression relies on global `dofault`; that is a coarse, non-thread-safe control.
- The visible file is SH1/SH2-centric; partial support for other SH family members is mostly commentary, not shown implementation.

Study notes:
- Pay attention to `doSStep`/`undoSStep`: this file computes next-PC from decoded SH branch forms rather than using a CPU trace flag.
- The serial and vector-table code make this file closer to a board bring-up stub than the more generic protocol-only stubs.

## `sources/binutils-gdb/gdb/stubs/sparc-stub.c`
Purpose: SPARC remote stub that traps low-level exceptions, spills register windows, exposes core register state to GDB, and safely handles memory faults during protocol-driven memory access.

Important symbols/configuration:
- `NUMREGS 72`, `enum regnames`: global/out/local/in windows plus FP placeholders and control registers.
- `trap_low`: major assembly entry that handles invalid-window recovery, trap-stack switching, register capture, and `rett`-based resume.
- `hard_trap_info[]`: trap-type to signal mapping and list of commandeered traps.
- `set_mem_fault_trap`, `mem_err`, `mem2hex`, `hex2mem`: temporary trap redirection for fault-tolerant memory access.
- `handle_exception(unsigned long *registers)`: packet processor and register marshaler.

Dependencies:
- External: `putDebugChar`, `getDebugChar`, `exceptionHandler`, `flush_i_cache`.
- Deep dependence on SPARC register windows, `psr/wim/tbr`, and trap semantics.
- Assumes specific trap types for breakpoint (`ta 1`) and memory exceptions.

Integration role:
- Rebinds selected hardware traps to `trap_low`.
- Converts live SPARC windowed register state into flat GDB register ordering by combining saved globals/outs with locals/ins from the stack frame.
- Flushes I-cache on continue, acknowledging self-modifying code/breakpoint writes.

Risks:
- Floating-point state is declared in the register map but not actually implemented; `g` fills FPU registers with zeroes.
- Memory-fault handling temporarily steals trap 9; unsafe if nested faults or unrelated accesses occur simultaneously.
- Trap handler reentrancy is manually tracked with `in_trap_handler`; recursion paths are delicate.
- Resume path must preserve CWP bits in `PSR`; `G` explicitly masks them, which is correct but easy to regress.

Study notes:
- `trap_low` is the heart of the file; most of the stub’s correctness comes from that assembly, not the C packet loop.
- Compare register serialization in `g`/`G` with the enum layout to understand how SPARC windows are flattened for GDB.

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
