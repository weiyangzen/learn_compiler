## `sources/binutils-gdb/sim/mips/interp.c`
Central MIPS simulator glue for the GDB `sim` framework. It owns simulator bring-up (`sim_open`), command-line options, board/memory-map setup, monitor/firmware emulation, register fetch/store hooks, reset, exception dispatch, coprocessor helpers, and trace-file support.

Important symbols/configuration:
- `sim_open`, `sim_create_inferior`, `mips_sim_close`, `ColdReset`
- `mips_option_handler` with `--dinero-trace`, `--dinero-file`, `--firmware`, `--board`, `--info-memory`
- Firmware trap machinery via `RSVD_INSTRUCTION*`, `idt_monitor_base`, `pmon_monitor_base`, `lsipmon_monitor_base`
- Exception and debug flow in `signal_exception`, `mips_core_signal`, `mips_cpu_exception_*`
- Register ABI bridge in `mips_reg_fetch` / `mips_reg_store`
- CP0/CP1/MDMX-facing helpers: `decode_coproc`, `cop_lw/ld/sw/sd`, `mips16_entry`

Dependencies/integration:
- Depends heavily on `sim-main.h` macros/state layout, BFD ELF headers, simulator core APIs (`sim_*`, `sim_hw_parse`, `sim_do_commandf`), generated instruction metadata (`itable`)
- Integrates generated execution engines with runtime state, board devices, firmware stubs, and GDB register access

Risks:
- Explicit comment notes current address translation truncates to 32 bits; several memory/firmware assumptions depend on that
- Register numbering/widths are tightly coupled to GDB conventions and compile-time target settings
- Reserved-instruction firmware traps are ISA-fragile by design
- Board setup is hardcoded and side-effectful; small config changes can alter memory aliases/device wiring substantially
- `sim_monitor` implements only a narrow syscall/monitor subset and some paths are intentionally incomplete or warning-only

Study notes:
- Read `sim_open` first for lifecycle and memory/device topology
- Then trace `signal_exception` and `sim_monitor` to understand stop/restart behavior and monitor emulation
- `mips_reg_fetch/store` are the key host/target endian and width conversion points

## `sources/binutils-gdb/sim/mips/local.mk`
Automake fragment for building the MIPS simulator, including generated decoder/engine sources and multi-ISA variants.

Important symbols/configuration:
- `AM_CPPFLAGS_%C%` injects subtarget, word size, FP mode, and FP register size
- `SIM_MIPS_GEN_MODE_SINGLE`, `SIM_MIPS_GEN_MODE_M16`, `SIM_MIPS_GEN_MODE_MULTI` select generated object sets
- `BUILT_SOURCES`, `%C%_BUILD_OUTPUTS`, and `stamp-*` rules drive `igen` generation
- `%C%_SIM_EXTRA_HW_DEVICES = tx3904cpu tx3904irc tx3904tmr tx3904sio`
- `libsim.a` links `interp.o`, generated engine objects, common objects, device models, `cp1.o`, `dsp.o`, `mdmx.o`, `sim-main.o`, `sim-resume.o`

Dependencies/integration:
- Relies on `IGEN_RUN`, `.igen` ISA descriptions, `.dc` decode configs, and configure-time variables such as `SIM_MIPS_MULTI_IGEN_CONFIGS`
- Generates `itable.*`, decode/semantics/model/support/engine files, and derived run loops for MIPS16 and microMIPS

Risks:
- Build logic is mode-sensitive and order-sensitive; missing or stale generated files can break dependency resolution
- Multi-mode generation uses shell/sed templating, which is brittle to naming/layout changes
- Comments acknowledge Automake and multi-run dependency workarounds

Study notes:
- The stamp targets show exactly which generated files exist in each simulator mode
- `stamp-gen-mode-multi-run` explains how `m16run.c`/`micromipsrun.c` are templated into per-config run loops

## `sources/binutils-gdb/sim/mips/m16run.c`
Execution loop for the mixed MIPS16/MIPS32 simulator mode.

Important symbols/configuration:
- `sim_engine_run` is the only entry point here
- Uses `cia & 1` to distinguish MIPS16 vs normal 32-bit instruction stream
- Dispatches through generated decoders: `m16_idecode_issue` or `m32_idecode_issue`
- Executes `ENGINE_ISSUE_PREFIX_HOOK()` each cycle, then processes simulator events

Dependencies/integration:
- Depends on generated headers `m16_idecode.h` and `m32_idecode.h`
- Uses `IMEM16` / `IMEM32` macros and event queue support from `sim-main.h` / `sim-engine.h`

Risks:
- ISA mode detection is purely PC-bit based in this loop
- Event processing mutates PC after each tick, so control flow depends on external event handlers and exceptions

Study notes:
- Minimal wrapper: most behavior lives in generated decode/semantics and `ENGINE_ISSUE_PREFIX_HOOK`
- Compare with `micromipsrun.c` to see the more explicit ISA-mode state machine

## `sources/binutils-gdb/sim/mips/mdmx.c`
Implements the MIPS MDMX ASE: packed vector arithmetic/logical ops, condition-code updates, pick/shuffle ops, accumulators, and rounding/packing behavior.

Important symbols/configuration:
- Format/selector logic: `MX_fmt`, `VT_select`, `MX_FMT`, `MX_VT`, `QH_ELEM`, `OB_ELEM`
- Main entry points: `mdmx_cpr_op`, `mdmx_cc_op`, `mdmx_pick_op`, `mdmx_acc_op`, `mdmx_rac_op`, `mdmx_wacl`, `mdmx_wach`, `mdmx_round_op`, `mdmx_shuffle`
- Dispatch tables (`qh_func`, `ob_func`, `qh_acc`, `ob_acc`, `qh_round`, `ob_round`) map opcode families to element-wise helpers

Dependencies/integration:
- Uses `sim-main.h` register/FPR/ACC macros (`ValueFPR`, `SETFCC`, `GETFCC`, `ACC`)
- Intended to be called from generated instruction semantics, not to decode instructions itself

Risks:
- File explicitly relies on two’s-complement and sign-extending right shifts for signed types
- Many operations assume enum/op indexes are valid; bad decode inputs would index dispatch tables directly
- `Unpredictable()` paths halt behavior rather than model variant-specific hardware quirks

Study notes:
- The code is organized by semantic family: CPR writeback, CC tests, picks, accumulators, rounding, shuffle
- QH and OB paths are parallel; learning one usually explains the other

## `sources/binutils-gdb/sim/mips/micromipsrun.c`
Run loop for microMIPS-capable simulation, including switching between MIPS32 and microMIPS execution.

Important symbols/configuration:
- `micromips_instruction_decode` chooses 16-bit vs 32-bit microMIPS decode based on instruction form or forced delay-slot size
- `sim_engine_run` tracks `state->isa_mode` and switches back to microMIPS when PC low bit indicates it
- Uses three generated decoders: `micromips16_idecode_issue`, `micromips32_idecode_issue`, `micromips_m32_idecode_issue`

Dependencies/integration:
- Depends on `struct mips_sim_state::isa_mode` from `sim-main.h`
- Uses generated microMIPS headers plus normal `IMEM32` for MIPS32 mode
- Shares event loop structure with `m16run.c`

Risks:
- Mixed-mode control depends on both `isa_mode` state and tagged addresses
- Invalid forced 16-bit delay-slot decode aborts immediately
- Comments note this file duplicates only a subset of generated support macros to avoid config mismatches

Study notes:
- Useful file for understanding how the simulator models ISA mode transitions without separate CPU objects
- `MICROMIPS_MINOR_OPCODE` is the visible heuristic for choosing 16-bit vs 32-bit microMIPS decode

## `sources/binutils-gdb/sim/mips/sim-main.c`
Inline implementation file for core MIPS memory access, instruction fetch, cache/sync stubs, and pending-write draining.

Important symbols/configuration:
- `load_memory` / `store_memory` normalize aligned/misaligned core accesses, trace them, and handle endian lane placement
- `ifetch32` / `ifetch16` model instruction fetch via the same memory machinery
- `cache_op` and `sync_operation` are mostly placeholders/stubs
- `pending_tick` drains delayed register writes from the fixed pending-write queue

Dependencies/integration:
- Included through `sim-main.h` when `H_REVEALS_MODULE_P (SIM_MAIN_INLINE)` is true
- Uses many macros/state fields from `sim-main.h`: endianness, access lengths, tracing, pending slots, exception helpers
- Bridges generated semantics to the lower-level `sim_core_read_*` / `sim_core_write_*` APIs

Risks:
- Cache behavior is largely unimplemented; many operations only warn or fault
- Boundary checks abort on accesses crossing natural alignment windows
- `pending_tick` mutates raw destinations via stored pointers; correctness depends on queue discipline elsewhere

Study notes:
- This is the concrete backend behind `LoadMemory`, `StoreMemory`, `IMEM16`, `IMEM32`, and `PENDING_TICK`
- Endian/reverse-endian handling is centralized here

## `sources/binutils-gdb/sim/mips/sim-main.h`
Primary MIPS simulator internal ABI: CPU/state structs, register layout, status/cause bits, exception codes, memory-access macros, FPU/MDMX interfaces, and pending-write machinery.

Important symbols/configuration:
- `struct mips_sim_cpu` defines architectural state: GPRs, CP0-ish slots, FPR storage/state, MDMX accumulator, pending queue, LLBit, exception snapshots
- Key register macros: `GPR`, `PC`, `SR`, `CAUSE`, `EPC`, `Debug`, `DEPC`, `DSPCR`, `FGR`, `FPR_STATE`
- Exception and status definitions: `enum ExceptionCause`, `status_*`, `cause_*`
- Execution helpers: `ENGINE_ISSUE_PREFIX_HOOK`, `PENDING_*`, `LoadMemory`, `StoreMemory`, `IMEM*`, `SignalException*`
- Declares the FP, MDMX, monitor, coprocessor, and microMIPS helper APIs consumed across the simulator

Dependencies/integration:
- Depends on `sim-basics.h`, `sim-base.h`, BFD ELF headers, FPU support headers, ALU headers
- Serves as the contract between handwritten runtime code and generated instruction engines

Risks:
- Very macro-heavy; behavior is spread across inline expansions and shared names like `CPU`, `SD`, `cia`
- Register numbering and several architectural assumptions are hardcoded
- Duplicate macro definitions for some status bits indicate legacy layering
- Many helpers assume correct calling context rather than type-safe encapsulation

Study notes:
- Best starting point for understanding simulator state layout
- Follow `struct mips_sim_cpu`, then `SignalException*`, `LoadMemory`/`IMEM*`, then pending-write macros

## `sources/binutils-gdb/sim/mn10300/dv-mn103cpu.c`
MN10300 CPU “device” model that exposes control registers to the simulator bus and delivers reset/NMI/level interrupts into CPU state.

Important symbols/configuration:
- `struct mn103cpu` tracks mapped register block, pending interrupt state, IVRs, and control registers
- `mn103cpu_finish` installs I/O and port callbacks and attaches the register block from the `reg` property
- `deliver_mn103cpu_interrupt` performs stack/PSW/PC updates for NMI and level interrupts and emits `ack`
- `mn103cpu_io_read_buffer` / `mn103cpu_io_write_buffer` implement register accesses

Dependencies/integration:
- Depends on MN10300-specific CPU macros from local `sim-main.h`/`mn10300-sim.h`
- Interacts with the generic hardware framework (`hw_*`) and event queue
- Consumes interrupt levels from `mn103int` and acknowledges accepted ones back out

Risks:
- Assumes only processor 0 exists
- Reset path aborts rather than modeling full hardware reset
- Pending interrupt scheduling is intentionally simple and potentially inefficient
- Register map is only partially modeled; many writes are ignored

Study notes:
- Read together with `dv-mn103int.c`; this file is the CPU-side half of interrupt delivery
- The `reg` property determines where the CPU control block becomes memory-mapped

## `sources/binutils-gdb/sim/mn10300/dv-mn103int.c`
MN103002 interrupt controller device model, including NMI groups, level-triggered groups, ICR/IAGR/EXTMD register blocks, and CPU-facing `nmi`/`level` signaling.

Important symbols/configuration:
- `struct mn103int_group` stores level, enable/request/input masks, trigger type, and NMI vs level-group classification
- `mn103int_finish` initializes groups and register blocks from the multi-entry `reg` property
- `find_highest_interrupt_group` and `push_interrupt_level` drive CPU-visible priority output
- `mn103int_port_event` handles incoming IRQ lines and CPU `ack`
- `read_icr` / `write_icr`, `read_iagr`, `read_extmd` / `write_extmd` implement the controller register model

Dependencies/integration:
- Uses simulator hardware framework and emits events toward `mn103cpu`
- External devices such as timers/serial controllers are expected to drive named interrupt input ports

Risks:
- Edge-triggered semantics are simplified: any event triggers, not true rising/falling discrimination
- Level-sensitive semantics ignore active-high vs active-low distinctions
- `ioctl` path directly synthesizes a SYSEF/NMI-like request via hardcoded group logic

Study notes:
- Priority is inverted numerically: lower level means higher priority
- The controller’s visible behavior is mostly driven by `request & enable` and the group `level`

## `sources/binutils-gdb/sim/mn10300/dv-mn103iop.c`
MN103002 I/O port 0-3 device model with output, mode, direction/control, dedicated-function selection, and pin registers.

Important symbols/configuration:
- `struct mn103iop` holds five mapped register blocks and four `mn10300_ioport` instances
- `mn103iop_finish` initializes default register values, especially `port[2].output_mode`, `p2ss`, `p4ss`
- `decode_addr` maps offsets to `P*OUT`, `P*MD`, `P*DIR`, `P*IN`, `P2SS`, `P4SS`
- Read/write helpers enforce per-register width and writable-bit restrictions

Dependencies/integration:
- Uses only the generic hardware/bus framework here; no port-event wiring is exposed in the visible code
- Register placement is configured entirely through the `reg` property

Risks:
- Model is mostly register storage with validation; no visible external pin behavior or edge propagation
- Many accesses abort on unsupported widths or writes to read-only fields
- `port[i].event` exists but is unused in the visible code

Study notes:
- Treat as a memory-mapped register block model first; external electrical behavior is not visible here
- Pay attention to which bits are writable on P3/P2SS/P4SS

## `sources/binutils-gdb/sim/mn10300/dv-mn103ser.c`
MN103002 serial device model for serial ports 0-2, with memory-mapped control/status/buffer registers and host I/O bridging.

Important symbols/configuration:
- `struct mn103ser` stores one register block, three serial channels, `SC2TIM`, and a selectable input reader
- `mn103ser_finish` chooses `sim_io_poll_read` vs `sim_io_read` based on `poll?`
- `do_polling_event` polls either `dv_sockser` or stdin, sets `RRDY`, updates RXB, and signals receive interrupt ports
- Register handlers cover `SCxCTR`, `SCxICR`, `SCxTXB`, `SCxRXB`, `SCxSTR`, `SC2TIM`

Dependencies/integration:
- Integrates with `dv_sockser` for socket-backed serial I/O, otherwise host stdio
- Emits named receive/transmit interrupt events for the MN10300 interrupt controller

Risks:
- Device behavior is simplified to single-byte buffers and polling
- Status/interrupt semantics are only partially modeled; some control bits are treated as read-only masks without deeper behavior
- Read of RXB clears `RRDY`, so consumer timing matters

Study notes:
- The real host I/O bridge is in `write_txb`, `read_status_reg`, and `do_polling_event`
- Good companion file to `dv-mn103int.c` because serial receive/transmit events feed interrupt groups

## `sources/binutils-gdb/sim/mn10300/dv-mn103tim.c`
MN103002 timer device model for 8-bit timers 0-3, 16-bit timers 4-5, and special-case timer 6, including memory-mapped mode/base/counter registers and interrupt outputs.

Important symbols/configuration:
- `struct mn103tim` stores mapped blocks, regular timer regs, runtime timer state, and special timer-6 regs
- `mn103tim_finish` initializes timer registers and event slots
- `write_mode_reg` starts/stops timers 0-5, computes cascade dividers, and schedules `do_counter_event`
- `write_tm6md` handles timer 6 start/stop and schedules `do_counter6_event`
- `read_counter` derives current count from `start`, `div_ratio`, and queue time instead of storing a live counter

Dependencies/integration:
- Uses event queue scheduling and emits underflow/compare interrupt outputs via named ports
- Expected to feed `mn103int` interrupt input lines

Risks:
- Timer 6 is only partially special-cased; compare A/B registers exist but visible event generation only covers underflow
- Cascading rules are enforced with aborts, and several hardware invariants are assumed rather than modeled leniently
- Counter state is computed, not fully materialized, so writes during active counting rely on those assumptions

Study notes:
- The distinction between `reg[*].base/mode` and `timer[*].start/div_ratio/event` is central
- Read `write_mode_reg` and `read_counter` together to understand how timer state is represented
