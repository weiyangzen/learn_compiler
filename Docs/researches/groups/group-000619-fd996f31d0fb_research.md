## `sources/binutils-gdb/sim/iq2000/sem-switch.c`
Purpose: machine-generated IQ2000 semantic dispatcher using a big threaded/switch execution loop. It maps decoded instruction IDs to per-instruction behavior and supports both fast and full execution paths.

Important symbols/configuration: `DEFINE_LABELS` populates `CPU_IDESC(...).sem_fast_lab/sem_full_lab`; `DEFINE_SWITCH` emits the execution loop; `FAST_P` strips tracing; `WITH_SCACHE_PBB` changes control flow to direct handler chaining; macros like `SEM_NEXT_VPC`, `SEM_BRANCH_*`, `GET_H_GR`/`SET_H_GR`, `GETMEM*`/`SETMEM*` do most architectural work.

Dependencies: `sim-main.h`-provided CPU/memory helpers, CGEN runtime macros, per-basic-block helpers such as `iq2000bf_pbb_begin/chain/cti_chain`, and exception helpers `do_break`, `do_syscall`, `sim_engine_invalid_insn`.

Integration role: hot-path executor for the IQ2000 simulator. It is the switch-form counterpart to `sem.c`’s function-form semantics and is selected by generated main-loop code when switch dispatch is enabled.

Risks: many visible non-core instructions are stubbed as `((void) 0); /*nop*/`, so decode coverage may exceed behavioral coverage; `add`/`addu` and `sub`/`subu` currently share the same arithmetic macro, so signed-overflow distinctions are not visible here; heavy macro indirection makes debugging and auditing branch-delay behavior difficult.

Study notes: implemented visible behavior covers arithmetic/logical ops, branches/jumps with likely/delay-slot handling, loads/stores, `break`/`syscall`, and some IQ2000-specific byte/word merge ops (`ado16`, `ram`, `mrgb`, `bmb*`, `ldw`, `sdw`). `abuf->written` tracks side effects for some ops, especially branches and compare/set instructions.

## `sources/binutils-gdb/sim/iq2000/sem.c`
Purpose: machine-generated per-instruction semantic functions for IQ2000, one C function per opcode plus a semantic-function table initializer.

Important symbols/configuration: `SEM_FN_NAME(iq2000bf,...)` produces either full or fast variants depending on `FAST_P`; `sem_fns[]` maps `IQ2000BF_INSN_*` enums to handlers; `SEM_FN_NAME(iq2000bf,init_idesc_table)` installs handlers into `IDESC`.

Dependencies: `sim-main.h`, `cgen-mem.h`, `cgen-ops.h`, CGEN semantic macros, and the same helper layer used by `sem-switch.c`.

Integration role: non-switch semantic backend. Decoder/IDESC initialization points semantic calls here when function-pointer dispatch is used.

Risks: same visible behavioral gaps as `sem-switch.c` because many instructions are explicit no-ops; generated duplication means bugs must usually be fixed in the CGEN source, not here; handler validity depends on `CGEN_INSN_MACH_HAS_P`, so bad machine metadata would silently route to `x_invalid`.

Study notes: this file is easier to read than `sem-switch.c` because each instruction is isolated. `x_invalid`, `x_before`, `x_after`, `x_chain`, and `x_begin` are virtual instructions used by the execution engine, not ISA-visible instructions.

## `sources/binutils-gdb/sim/iq2000/sim-if.c`
Purpose: IQ2000 simulator entry points for opening a simulator instance and creating an inferior.

Important symbols/configuration: `sim_open` sets `STATE_MACHS`, default model `"iq2000"`, `current_alignment = STRICT_ALIGNMENT`, and `current_target_byte_order = BFD_ENDIAN_BIG`; it allocates CPU-private storage sized as `struct iq2000_sim_cpu`; it creates two memory regions using `IQ2000_INSN_*` and `IQ2000_DATA_*` constants. `sim_create_inferior` sets the PC from the BFD start address or `CPU2INSN(0)`.

Dependencies: simulator core (`sim_state_alloc`, `sim_parse_args`, `sim_config`, `sim_post_argv_init`), BFD, libiberty argv helpers, CGEN CPU descriptor setup (`iq2000_cgen_cpu_open_1`, `iq2000_cgen_init_dis`), and `sim-main.h`.

Integration role: architecture-specific bootstrap glue between generic sim infrastructure and the IQ2000 backend.

Risks: hard-coded big-endian/strict-alignment defaults may be easy to overlook during porting; startup always works through CPU 0 in `sim_create_inferior`; memory map is fixed to two regions and depends on the ELF constants matching the ISA model.

Study notes: `free_state` carefully tears down modules, CPU allocations, and sim state on every error path. The disassembler wrapper exists only to bind `sim_cgen_disassemble_insn` into the CPU descriptor.

## `sources/binutils-gdb/sim/iq2000/sim-main.h`
Purpose: central IQ2000 simulator header defining CPU-private storage, memory mapping helpers, and core simulator hooks.

Important symbols/configuration: `WITH_SCACHE_PBB 1` enables the scache/per-basic-block execution style globally for this family; `struct iq2000_sim_cpu` conditionally embeds `IQ2000BF_CPU_DATA` under `WANT_CPU_IQ2000BF`; address translation macros `CPU2DATA`, `DATA2CPU`, `CPU2INSN`, `INSN2CPU`; memory sizes `IQ2000_INSN_MEM_SIZE` and `IQ2000_DATA_MEM_SIZE`; declarations for `get_h_pc`, `set_h_pc`, `do_syscall`, `do_break`.

Dependencies: sim core headers, CGEN sim support, IQ2000 opcode/descriptor headers, and ELF memory-layout constants from `elf/iq2000.h`.

Integration role: shared contract between the generated IQ2000 CGEN code and handwritten simulator glue.

Risks: the comment explicitly warns that conditional CPU-struct layout based on `WANT_CPU_*` is a bug source; address translation assumes a split instruction/data space and masks instruction addresses with `~IQ2000_INSN_MASK`, which is subtle and easy to misuse.

Study notes: `SIM_CORE_SIGNAL` is redirected to `iq2000_core_signal`, so memory/address faults are architecture-specific. This header is where the simulator’s memory topology is concretely defined.

## `sources/binutils-gdb/sim/lm32/arch.c`
Purpose: machine-generated declaration of the supported LM32 simulator machine list.

Important symbols/configuration: `lm32_sim_machs[]` conditionally includes `&lm32_mach` when `HAVE_CPU_LM32BF` is enabled.

Dependencies: `sim-main.h`, BFD, and the externally defined `lm32_mach`.

Integration role: plugs available LM32 machine descriptions into generic simulator setup.

Risks: minimal code, but machine availability is entirely compile-time gated; if `HAVE_CPU_LM32BF` is not defined, the list is empty.

Study notes: this is the architecture-level companion to generated CPU-specific headers and decode tables.

## `sources/binutils-gdb/sim/lm32/arch.h`
Purpose: machine-generated LM32 architecture constants and small enums used by the simulator/model code.

Important symbols/configuration: `TARGET_BIG_ENDIAN 1`; word/address typedef aliases `WI`, `UWI`, `AI`, `IAI`; `MODEL_TYPE` currently only `MODEL_LM32`; `UNIT_TYPE` currently only `UNIT_LM32_U_EXEC`.

Dependencies: none beyond the types expected by surrounding CGEN-generated code.

Integration role: defines the machine/model namespace consumed by generated decode, model, and execution support.

Risks: endianness is fixed here; extending model/unit support requires regenerated code across the backend, not just local edits.

Study notes: the tiny enum sets show this backend currently models a single machine and a single execution unit.

## `sources/binutils-gdb/sim/lm32/cpu.c`
Purpose: machine-generated accessor wrappers for LM32 architectural state.

Important symbols/configuration: getters/setters for `h_pc`, `h_gr[32]`, and `h_csr[32]`: `lm32bf_h_pc_get/set`, `lm32bf_h_gr_get/set`, `lm32bf_h_csr_get/set`.

Dependencies: `sim-main.h` and `cgen-ops.h`; actual storage comes from `LM32BF_CPU_DATA` macros in `cpu.h`.

Integration role: these wrappers are used by register access, device models, and other handwritten code that should not reach directly into macros.

Risks: no bounds checking on register indices; callers must supply valid CSR/GPR numbers.

Study notes: this is intentionally thin glue around the generated `CPU(...)` access macros.

## `sources/binutils-gdb/sim/lm32/cpu.h`
Purpose: machine-generated LM32 CPU-family definition covering architectural state, argument-buffer layouts, extraction macros, and semantic support types.

Important symbols/configuration: `LM32BF_CPU_DATA` contains `h_pc`, `h_gr[32]`, `h_csr[32]`; accessor macros `GET_H_*`/`SET_H_*`; `union sem_fields` defines semantic operand layouts and PBB helper records; `struct argbuf` stores decoded instruction metadata, write-tracking, and operands; many `EXTRACT_IFMT_*` macros define bitfield decoding logic.

Dependencies: `cgen-engine.h` and the generated execution engine contracts (`IDESC`, `SCACHE`, tracing/profiling hooks).

Integration role: foundational generated ABI between decoder, semantic handlers, and main-loop code.

Risks: field layout is dense and macro-heavy; multiple semantic formats reuse the same storage structs, so mismatched `sfmt` selection would corrupt operand interpretation; direct bit-extraction macros embed ISA encoding assumptions.

Study notes: the extraction macros are useful for understanding LM32 instruction encodings without reading the opcode tables. PBB support fields in `union sem_fields` show this backend is generated with scache/basic-block execution enabled.

## `sources/binutils-gdb/sim/lm32/cpuall.h`
Purpose: umbrella generated CPU header that conditionally pulls in the LM32 family-specific generated pieces.

Important symbols/configuration: under `WANT_CPU_LM32BF`, it includes `eng.h`, `cpu.h`, and `decode.h`; otherwise it provides minimal fallback `argbuf` and `scache` structs.

Dependencies: generated headers plus external declaration of `lm32_mach`.

Integration role: lets shared code include one header while still getting either the full CPU-specific definitions or a stripped generic view.

Risks: build correctness depends on the right `WANT_CPU_*` defines being present before inclusion; the fallback structs are intentionally incomplete.

Study notes: this header is mostly about compile-time composition, not runtime behavior.

## `sources/binutils-gdb/sim/lm32/decode.c`
Purpose: machine-generated LM32 instruction decoder plus IDESC table initialization.

Important symbols/configuration: static `lm32bf_insn_data[LM32BF_INSN__MAX]`; `lm32bf_insn_sem[]` maps opcode-table instruction types to semantic-format enums; `init_idesc` fills `IDESC` fields from CGEN metadata; `lm32bf_decode` performs opcode dispatch and operand extraction, then stores fields into `ARGBUF`.

Dependencies: `sim-main.h`, `sim-assert.h`, `cgen-mem.h`, `cgen-ops.h`, generated `LM32BF_INSN_*` / `LM32BF_SFMT_*` enums, and CPU descriptor tables from CGEN.

Integration role: front end of LM32 execution. Every fetched instruction goes through this decoder before semantic execution.

Risks: decoding is entirely generated and highly pattern/mask-driven, so hand edits are fragile; invalid encodings fall back to `X_INVALID`; operand extraction stores raw/sign-extended forms per format, so downstream semantics must match the exact `sfmt`.

Study notes: the top-level switch dispatches primarily on the 6-bit opcode and then uses secondary masks for R-type style forms. Extraction helpers also compute branch/call targets relative to `pc`, so control-flow immediates arrive pre-expanded in `ARGBUF`.

## `sources/binutils-gdb/sim/lm32/decode.h`
Purpose: generated public interface for LM32 decode and semantic-table initialization, plus instruction/format enums.

Important symbols/configuration: declarations for `lm32bf_decode`, `lm32bf_init_idesc_table`, `lm32bf_sem_init_idesc_table`, `lm32bf_semf_init_idesc_table`; `LM32BF_INSN_TYPE` and `LM32BF_SFMT_TYPE` enums; model/profiling hook declarations.

Dependencies: the generated CPU/semantic code and handwritten model hooks.

Integration role: shared header used by decode, semantics, and engine setup code to agree on instruction IDs and semantic formats.

Risks: enum order is ABI-like inside the simulator because tables index directly by `LM32BF_INSN_*`; any regeneration drift affects multiple generated files at once.

Study notes: the presence of both `sem` and `semf` init entry points mirrors full vs fast semantic backends, as in IQ2000.

## `sources/binutils-gdb/sim/lm32/dv-lm32cpu.c`
Purpose: handwritten LM32 CPU device model for simulator hardware wiring, specifically interrupt input handling.

Important symbols/configuration: 32 input ports `int0`..`int31`; `lm32cpu_finish` installs ports and event callback; `lm32cpu_port_event` latches external interrupts into CSR `IP`; `deliver_lm32cpu_interrupt` checks `IE`, `IM`, and `IP`, saves PC to GPR 30, jumps to `EBA + LM32_EID_INTERRUPT * 32`, and updates `IE`.

Dependencies: `hw-main.h`, `sim-main.h`, LM32 CSR/exception constants, and CPU accessor wrappers from generated code.

Integration role: bridges external interrupt-producing devices to architectural interrupt state and exception delivery.

Risks: uses a global static `s_ui_ExtIntrs`, so interrupt state is not instance-local; logic hardcodes CPU 0; polling is explicitly noted as inefficient because it reschedules until interrupts clear; deasserting a port only clears the external bitmap, not the CSR `IP` bit.

Study notes: interrupt servicing happens via queued hw events so it occurs after the current instruction completes. The exception path is visible and simple: save PC, vector through `EBA`, clear/stack IE via a literal `0x2`.

## `sources/binutils-gdb/sim/lm32/dv-lm32timer.c`
Purpose: handwritten LM32 timer peripheral model with MMIO registers and one interrupt output.

Important symbols/configuration: registers `STATUS`, `CONTROL`, `PERIOD`, `SNAPSHOT`; control bit `0x4` starts the timer; control bit `0x1` both enables restart behavior and is used in the interrupt-generation check; `do_timer_event` decrements `snapshot`, reloads from `period` when enabled, and asserts the interrupt port at zero.

Dependencies: simulator hardware framework (`hw-main.h`), attachment/property helpers, and general sim assertions.

Integration role: MMIO timer device attachable to an LM32 system bus, generating interrupts through the `int` output port.

Risks: the same control bit appears to gate both restart and interrupt generation in the visible code; interrupt output is asserted but no visible deassert path exists here; writes schedule timer events but do not cancel prior ones, so repeated start writes may stack events depending on hw queue semantics.

Study notes: `attach_lm32timer_regs` reads the device-tree-like `"reg"` property and maps the device into its parent bus. MMIO access is 32-bit big-endian byte assembly/disassembly only.

## `sources/binutils-gdb/sim/lm32/dv-lm32uart.c`
Purpose: handwritten LM32 UART peripheral model with MMIO registers, interrupt output, console-backed TX/RX, and very simple timing.

Important symbols/configuration: registers `RBR/THR`, `IER`, `IIR`, `LCR`, `MCR`, `LSR`, `MSR`, `DIV`; interrupt enable bits `LM32_UART_IER_RX_INT` and `LM32_UART_IER_TX_INT`; TX ready and RX ready status bits; `do_uart_tx_event` emits the buffered character via `printf`.

Dependencies: simulator hardware framework, `stdio.h`, `select()`/`timeval` for stdin polling, and LM32 sim headers.

Integration role: provides a usable console UART for LM32 simulated systems, including MMIO access and interrupt signaling.

Risks: RX path uses blocking `getchar()` once software reads RBR; TX output goes straight to host stdout with no buffering abstraction; only 32-bit MMIO accesses are supported; the visible code mostly implements TX interrupts, with RX interrupt enable defined but not obviously driven here; device state is not isolated from host terminal behavior.

Study notes: line control’s word-length bits are honored by masking the transmitted character before printing. `select()` on `stdin` is used to synthesize `LSR_RX_RDY`.

## `sources/binutils-gdb/sim/lm32/lm32-sim.h`
Purpose: handwritten LM32 simulator constants for CSR numbering and exception IDs.

Important symbols/configuration: CSR indexes such as `LM32_CSR_IE`, `LM32_CSR_IM`, `LM32_CSR_IP`, `LM32_CSR_EBA`; exception IDs such as `LM32_EID_BREAKPOINT`, `LM32_EID_INTERRUPT`, `LM32_EID_SYSTEM_CALL`.

Dependencies: `sim/sim-lm32.h`.

Integration role: shared constants used by device models, trap/exception logic, and register access code.

Risks: these integer constants are architectural ABI inside the simulator; mismatches against ISA documentation or GDB register expectations would be systemic.

Study notes: `LM32_CSR_EBA` is especially important because `dv-lm32cpu.c` vectors interrupts through it.

## `sources/binutils-gdb/sim/lm32/lm32.c`
Purpose: handwritten LM32 simulator support code for register fetch/store and optional profiling-model hooks.

Important symbols/configuration: `lm32bf_fetch_register` and `lm32bf_store_register` expose GPRs 0-31 plus `SIM_LM32_PC_REGNUM`; data is moved in target byte order via `SETTSI`/`GETTSI`. Under `WITH_PROFILE_MODEL_P`, before/after hooks are empty and `lm32bf_model_lm32_u_exec` returns the timing-unit completion value.

Dependencies: `sim-main.h`, `cgen-mem.h`, `cgen-ops.h`, generated CPU accessors, and register numbering from `sim/sim-lm32.h`.

Integration role: register bridge between the simulator core/GDB and the generated LM32 CPU state.

Risks: only PC is exposed beyond the 32 GPRs in the visible code; no CSR fetch/store path is present here; profiling hooks are stubbed, so timing support is structurally present but behaviorally minimal.

Study notes: return value `-1` indicates success in these register APIs; unsupported register numbers return `0`.

## `sources/binutils-gdb/sim/lm32/local.mk`
Purpose: Automake fragment describing how the LM32 simulator library, runner, generated files, and hardware-device objects are built.

Important symbols/configuration: `libsim.a` pulls in generated CGEN objects (`arch.o`, `cpu.o`, `decode.o`, `sem.o`, `mloop.o`, `model.o`) plus handwritten support (`lm32.o`, `sim-if.o`, `traps.o`, `user.o`) and device models (`lm32cpu`, `lm32timer`, `lm32uart`). `stamp-mloop` invokes `$(CGEN_GEN_MLOOP)` with `-mono -fast -pbb -switch sem-switch.c -cpu lm32bf`. `cgen-cpu-decode` regenerates `cpu.h`, `sem.c`, `sem-switch.c`, `model.c`, `decode.c`, `decode.h`.

Dependencies: Automake variables, CGEN generator scripts, `genmloop.sh`, and common sim build infrastructure.

Integration role: authoritative build recipe tying together generated and handwritten LM32 simulator pieces.

Risks: generated artifacts are numerous and tightly coupled; build behavior changes materially with `--disable-cgen-maint`; `sem-switch.c` and `mloop.c` are generator outputs, so patching them manually is not durable.

Study notes: `%C%_SIM_EXTRA_HW_DEVICES = lm32cpu lm32timer lm32uart` is the visible hook that adds the handwritten peripherals into the build.

## `sources/binutils-gdb/sim/lm32/mloop.in`
Purpose: shell-template source for generating the LM32 simulator main loop and engine header.

Important symbols/configuration: emits helper `extract()` and `execute()` functions; generated execution increments `LM32_CSR_CC` every instruction; supports `simple`, `scache`, and `pbb` extraction/execution modes; uses `FAST_P` to choose between stripped fast semantics and traced/profiled full semantics; optionally includes `sem-switch.c` when switch-based semantic dispatch is enabled.

Dependencies: generated decode/fill-argbuf routines, semantic function pointers, tracing/profiling macros, and `genmloop.sh`/CGEN substitution variables such as `@cpu@`.

Integration role: code generator template for the simulator’s hot loop, connecting fetch/decode, semantic execution, tracing, profiling, and PBB support.

Risks: behavior is split across generator-time options (`-fast`, `-pbb`, `-switch`), so debugging requires knowing the exact generated variant; cycle counting is simplistic here, with one CSR increment per instruction before semantic execution; the template aborts if a requested switch-based path is unavailable.

Study notes: the PBB extraction case records CTI endpoints and instruction counts, showing how the generated engine batches straight-line code. The full execution path wraps semantic calls with profiling/model/tracing hooks only for non-virtual instructions.
