## `sources/binutils-gdb/sim/m4/sim_ac_option_warnings.m4`
- Purpose: defines `SIM_AC_OPTION_WARNINGS`, the simulator-side autoconf macro that decides warning policy, optional `-Werror`, and per-context warning flag exports.
- Important symbols/config: `--enable-werror`, `--enable-build-warnings`, `--enable-sim-build-warnings`; generated vars `WARN_CFLAGS`, `WERROR_CFLAGS`, `BUILD_WARN_CFLAGS`, `BUILD_WERROR_CFLAGS`; helper macros `_SIM_TEST_WARNING_FLAG`, `_SIM_EXPORT_WARNING`, `_SIM_EXPORT_WARNING_FLAG`.
- Dependencies: standard autoconf/m4 primitives (`AC_ARG_ENABLE`, `AC_COMPILE_IFELSE`, `AC_SUBST`, `m4_map`), `GCC`, `host`, `cross_compiling`, and an external `development` shell variable.
- Integration role: configure-time filtering of supported warning flags before they reach simulator makefiles; also exports selected feature-style vars such as `SIM_CFLAG_WNO_SHADOW__LOCAL`.
- Risks: warning sets are GCC-centric and partly host-specific; `--enable-sim-build-warnings` reuses the generic `build_warnings` variable and prints “GDB specific” text, which looks copied rather than simulator-specific; unsupported warnings are silently dropped after probe, which can hide drift across compilers.
- Study notes: special handling exists for `-Wno-*` inversion and `-Wformat-nonliteral`; build-machine warning probes only run when not cross-compiling.

## `sources/binutils-gdb/sim/m4/sim_ac_option_xor_endian.m4`
- Purpose: defines `SIM_AC_OPTION_XOR_ENDIAN`, a configure switch for simulator “XOR bi-endian” behavior, exporting a compile-time constant.
- Important symbols/config: `--enable-sim-xor-endian=n`; default comes from optional macro arg `$1` or falls back to `8`; emits `WITH_XOR_ENDIAN` via `AC_DEFINE_UNQUOTED`.
- Dependencies: autoconf option parsing and preprocessor define generation.
- Integration role: converts user configure input into a C preprocessor setting consumed later by simulator sources.
- Risks: no numeric validation beyond accepting raw `enableval`; `AC_MSG_RESULT($sim_smp)` reports the wrong variable name, so configure output appears incorrect.
- Study notes: `yes` maps to `8`, `no` maps to `0`, so the feature is modeled as a byte-count parameter rather than a pure boolean.

## `sources/binutils-gdb/sim/m4/sim_ac_platform.m4`
- Purpose: defines `SIM_AC_PLATFORM`, the main platform-probing macro for simulator builds.
- Important symbols/config: bulk `AC_CHECK_HEADERS_ONCE` and `AC_CHECK_FUNCS_ONCE`, `AC_CHECK_MEMBERS` on `struct stat`, `AC_CHECK_TYPES`, `AC_CHECK_SIZEOF([void *])`, System V semaphore/shared-memory probes, termio/termios feature defines, `SDL_CFLAGS`, `TERMCAP_LIB`, `READLINE_LIB`, `READLINE_CFLAGS`, `HAVE_DECL_GETOPT`.
- Dependencies: autoconf, libtool (`LT_INIT`), pkg-config (`PKG_CHECK_MODULES`), target libraries (`socket`, `nsl`, `m`, `dl`, termcap-family, readline), and gnulib assumptions called out in comments.
- Integration role: centralizes portability defines and library discovery for simulator device code, console support, optional SDL support, and host OS quirks.
- Risks: several “supported” checks are compile-time only, not runtime/link-time guarantees; SDL detection intentionally drops `SDL_LIBS` because libs are `dlopen`ed, so consumers must respect that convention; readline fallback is hard-fail if no in-tree build and no system library.
- Study notes: Cygwin gets `-luser32` appended to termcap libs; in-tree `../readline` is preferred over system readline; Solaris and MinGW warning-related exceptions are handled elsewhere, not here.

## `sources/binutils-gdb/sim/m4/sim_ac_toolchain.m4`
- Purpose: defines `SIM_AC_TOOLCHAIN` and related helper macros for target/build compiler, assembler, linker, and C dialect setup.
- Important symbols/config: `AC_CANONICAL_TARGET`, `AC_PROG_CC`, `AC_C_BIGENDIAN`, `DTC`, `AR_FOR_BUILD`, `CC_FOR_BUILD`, `RANLIB_FOR_BUILD`, `CFLAGS_FOR_BUILD`, `CPPFLAGS_FOR_BUILD`, `LDFLAGS_FOR_BUILD`, `C_DIALECT`; target helper macros `SIM_AC_CHECK_TOOLCHAIN_FOR_PRIMARY_TARGET`, `_SIM_AC_TOOLCHAIN_FOR_TARGET`, `SIM_AC_TOOLCHAIN_FOR_TARGET`.
- Dependencies: autoconf tool discovery, pkg-config, GCC target-tool helpers (`GCC_TARGET_TOOL`), cross-compilation state, top-level `target_alias`.
- Integration role: establishes both host-build tools and per-target test tool variables, then enforces C11 support for simulator sources.
- Risks: cross-build defaults contain a typo, `LDLFAGS_FOR_BUILD`, so `LDFLAGS_FOR_BUILD` is not initialized in that branch; the C11 check is a hand-rolled workaround for autoconf 2.69 and will hard-fail on non-C11 compilers.
- Study notes: target-specific vars are accumulated into `SIM_TOOLCHAIN_VARS` for makefile export; “example-*” targets intentionally borrow host `CC` instead of `CC_FOR_TARGET`.

## `sources/binutils-gdb/sim/m68hc11/dv-m68hc11.c`
- Purpose: implements the core 68HC11/68HC12 CPU as a simulator hardware device, including register-space attachment, port I/O, reset/NMI/IRQ inputs, and synthetic input oscillators.
- Important symbols/config: `struct m68hc11cpu`, `struct input_osc`, `m68hc11cpu_ports`, option handlers `osc-set`/`osc-clear`/`osc-info`, `attach_m68hc11_regs`, `m68hc11cpu_set_port`, I/O hooks `m68hc11cpu_io_read_buffer` and `m68hc11cpu_io_write_buffer`.
- Dependencies: simulator hardware/event APIs (`sim_core_attach`, `hw_attach_address`, `hw_event_queue_schedule`), CPU wrapper type `struct m68hc11_sim_cpu`, and interrupt/timer helpers from `m68hc11-sim.h`.
- Integration role: this is the central device-tree node that other devices wire to for reset, capture, and port signal propagation; it also exposes simulator CLI controls for external oscillator inputs.
- Risks: `deliver_m68hc11cpu_interrupt` is empty even though IRQ/NMI/reset paths schedule it, so deferred interrupt delivery from port events looks unimplemented; `CPU_WRITE_PORT` is wired by `interp.c` but ignored here; `M6811_INIT` remap code uses `(val & 0x0F0) << 12` while info-printing uses low nibble for IO base, which looks inconsistent.
- Study notes: oscillator timing is expressed in CPU-frequency-derived quarter cycles; port A emulation also feeds pulse accumulator and input capture side effects.

## `sources/binutils-gdb/sim/m68hc11/dv-m68hc11eepr.c`
- Purpose: simulates the internal EEPROM device, including programming protocol via `PPROG`, persistent backing file storage, and reset-time mapping controlled by `CONFIG.EEON`.
- Important symbols/config: `struct m68hc11eepr`, `m6811eepr_memory_rw`, reset handler `m68hc11eepr_port_event`, I/O hooks for `M6811_PPROG` and `M6811_CONFIG`, state fields `eeprom_wmode`, `eeprom_waddr`, `eeprom_wbyte`, `eeprom_wcycle`.
- Dependencies: simulator memory/error APIs, host file I/O (`open/read/write`), CPU timing via `cpu_current_cycle`, and cross-file `config_desc`.
- Integration role: sits on both IO space and EEPROM memory space; reset from CPU decides whether the EEPROM memory range is attached at all, and writes persist to a host-side file.
- Risks: several conditionals appear copy/paste-fragile, notably `m68hc11_cpu->ios[M6811_PPROG] & M6811_PPROG` and `m68hc11_cpu->ios[M6811_BYTE] & M6811_ROW`, which mix register addresses/bit names in suspicious ways; file I/O assumes full reads/writes in one call; programming semantics are only partially guarded.
- Study notes: debugger/non-running writes bypass programming protocol and update EEPROM immediately; the last byte of the backing store is treated as the hidden next-reset `CONFIG` image.

## `sources/binutils-gdb/sim/m68hc11/dv-m68hc11sio.c`
- Purpose: simulates the SCI serial controller with baud-rate timing, polling-based RX/TX, and either `stdio` or TCP socket backend.
- Important symbols/config: `struct m68hc11sio`, `backend` property, `baud_cycle`, `data_length`, periodic events `tx_poll_event`/`rx_poll_event`, register handlers for `BAUD`, `SCCR1`, `SCCR2`, `SCSR`, `SCDR`.
- Dependencies: simulator event/I/O APIs, `dv-sockser` backend, CPU interrupt update path, and m68hc11 IO register definitions.
- Integration role: wired to CPU reset and register bus; raises SCI interrupt conditions by mutating `SCSR` and calling `interrupts_update_pending`.
- Risks: SCCR2 write handling appears to clear receiver status bits in `SCCR2` rather than `SCSR`; behavior is byte-oriented only despite comments mentioning 8-bit transfers; RX is driven by periodic polling, so timing is approximate and backend-latency-dependent.
- Study notes: bootstrap mode forces a simulated 1200-baud setup on reset; reading `SCSR` latches which receive-status bits should clear on the next `SCDR` read.

## `sources/binutils-gdb/sim/m68hc11/dv-m68hc11spi.c`
- Purpose: simulates the SPI peripheral, including clock scheduling, transfer-complete signaling, and write-collision detection.
- Important symbols/config: `struct m68hc11spi`, `clock`, `mode`, `clk_pin`, `spi_event`, transfer driver `m68hc11spi_clock`, register hooks for `SPCR`, `SPSR`, `SPDR`.
- Dependencies: simulator event APIs, CPU port writes via `m68hc11cpu_set_port`, interrupt update path, and shared register state in `m68hc11_sim_cpu`.
- Integration role: connected to CPU reset and IO register space; uses Port D pin changes to emulate outward SPI signaling while setting `SPIF`/`WCOL` in `SPSR`.
- Risks: read-side flag-clearing seeds `rx_clear_scsr` from `SCSR` instead of `SPSR`; transmit path drives Port D bit 2 while the comment says MOSI is PD3, so pin mapping looks inconsistent; receive data is never meaningfully sourced from an external device, so transfer completion is modeled more than full duplex exchange.
- Study notes: clock rate is modeled at 2x the visible SPI clock so each bit can have start/middle transitions; `SPDR` writes while a transfer is active set `WCOL`.

## `sources/binutils-gdb/sim/m68hc11/dv-m68hc11tim.c`
- Purpose: simulates the timer subsystem: free-running counter, RTI, COP/overflow scheduling, output compare, and input capture.
- Important symbols/config: `struct m68hc11tim`, event types `COP_EVENT`, `RTI_EVENT`, `OVERFLOW_EVENT`, `COMPARE_EVENT`, counter state `clock_prescaler` and `tcnt_adjust`, helpers `cycle_to_string`, `m68hc11tim_timer_event`.
- Dependencies: simulator event queue, shared CPU cycle counters (`cpu_absolute_cycle`, `cpu_current_cycle`), timer-related IO register block, and interrupt manager.
- Integration role: attached to the CPU reset and capture ports; other devices signal captures through the `capture` port, while this device raises timer flags and pending interrupts.
- Risks: reset path only explicitly reinitializes a subset of timer registers by writing `TMSK2` and `PACTL`; compare/overflow scheduling depends on precise cycle bookkeeping and is sensitive to register-write ordering; the code mixes hardware semantics and simulator-cycle compensation in a way that is difficult to audit.
- Study notes: `TCNT` is not stored directly; reads derive it from `cpu_absolute_cycle - tcnt_adjust`, which is the key model to understand before tracing timer bugs.

## `sources/binutils-gdb/sim/m68hc11/dv-nvram.c`
- Purpose: generic persistent RAM device backed by a file, intended for battery-backed non-volatile memory.
- Important symbols/config: `struct nvram`, property `file`, property `mode` with `save-all`, `save-modified`, `map`, and the read/write hooks `nvram_io_read_buffer` / `nvram_io_write_buffer`.
- Dependencies: simulator hardware attachment API plus host file I/O (`open`, `read`, `write`, `lseek`).
- Integration role: a simple mapped memory device used by `interp.c` as default persistent RAM for 68HC11/68HC12 boards.
- Risks: `map` mode is declared but hard-aborts as unimplemented; there is no visible device teardown to close the persistent fd in `save-modified` mode; out-of-range accesses are silently clipped rather than faulted.
- Study notes: `save-all` rewrites the entire backing file on every write, while `save-modified` keeps the file open and patches byte ranges in place.

## `sources/binutils-gdb/sim/m68hc11/emulos.c`
- Purpose: provides a minimal OS-emulation trap layer for simulator “syscalls”, mainly output, exit, and a small benchmarking helper.
- Important symbols/config: `emul_os`, `emul_write`, `emul_exit`, and non-Windows `emul_bench`; syscall numbers are dispatched from the instruction stream through `code`.
- Dependencies: CPU register/memory accessors from `m68hc11-sim.h`, `sim_engine_halt`, host `write`, and `gettimeofday` on non-Windows builds.
- Integration role: instruction interpreter can route special opcodes to `M6811_EMUL_SYSCALL`, giving test programs lightweight host services without a real OS.
- Risks: `emul_write` writes to file descriptor `0`, which is stdin, not stdout; benchmarking support is compiled out on Windows but the file still uses POSIX-style assumptions; the syscall ABI is ad hoc and only lightly documented in code.
- Study notes: `emul_exit` is important for GCC test/runtime integration because the bare-metal target otherwise has no meaningful process exit behavior.

## `sources/binutils-gdb/sim/m68hc11/gencode.c`
- Purpose: build-time code generator that emits the 68HC11/68HC12 instruction interpreters and cycle tables from declarative opcode tables.
- Important symbols/config: `struct m6811_opcode_pattern`, `struct m6811_opcode_def`, large opcode tables per page/CPU, and generator helpers `gen_fetch_operands`, `gen_save_result`, `gen_interp`, `gen_cycle_table`, `gen_interpreter`.
- Dependencies: `opcode/m68hc11.h`, `libiberty`, standard I/O/string support, and the operand mini-language encoded in `operands`/`insn_pattern` strings.
- Integration role: produces the C interpreter source that `interp.c` later installs as `cpu_interp_m6811` or `cpu_interp_m6812`; it is ABI-relevant because it defines executed instruction semantics and cycle accounting.
- Risks: the generator is stringly-typed and fragile by design; `print` uses `vsprintf` into a fixed buffer; instruction-size consistency checking is present but disabled with `#if 0`; typo-level mistakes in tables can silently become generated semantics.
- Study notes: the operand DSL is the core concept here; understand `gen_fetch_operands` and `gen_save_result` before reading the large opcode tables.

## `sources/binutils-gdb/sim/m68hc11/interp.c`
- Purpose: top-level simulator frontend for 68HC11/68HC12, responsible for simulator open/configure/reset/run flows, device-tree defaults, BFD/ELF integration, and register accessors.
- Important symbols/config: `sim_open`, `sim_prepare_for_program`, `sim_hw_configure`, `sim_board_reset`, `sim_engine_run`, `m68hc11_reg_fetch`, `m68hc11_reg_store`, and device info lists `dev_list_68hc11` / `dev_list_68hc12`.
- Dependencies: BFD, ELF `e_flags`, simulator core/framework APIs, hardware tree/parser APIs, and generated interpreter entry points `cpu_interp_m6811` / `cpu_interp_m6812`.
- Integration role: this is the simulator’s glue layer, building the default memory map and device tree, selecting the right CPU core, then driving instruction execution and event processing.
- Risks: several paths and behaviors are hardcoded, including default memory regions, device node names, and the reset event `hw_port_event (hw_cpu, 3, 0)` using a raw port index; board configuration is split between ELF-derived state and device-tree defaults, which makes startup behavior easy to misread.
- Study notes: banked-memory support depends on linker-defined symbols probed via `trace_sym_value`; `sim_hw_configure` is the place to trace why a default device exists even when no explicit board description was supplied.

## `sources/binutils-gdb/sim/m68hc11/interrupts.c`
- Purpose: models the interrupt controller/state machine, including pending-mask maintenance, vector dispatch, latency/history tracking, and simulator CLI commands for interrupt breakpoints.
- Important symbols/config: `interrupt_names`, `idefs`, `interrupts_initialize`, `interrupts_reset`, `interrupts_update_pending`, `interrupts_get_current`, `interrupts_process`, `interrupts_raise`, `interrupts_info`, plus CLI options `interrupt-info`, `interrupt-catch`, `interrupt-clear`.
- Dependencies: shared IO-register images in `m68hc11_sim_cpu`, simulator stop/halt APIs, memory/vector reads, and CPU CCR helpers.
- Integration role: device models call `interrupts_update_pending` after mutating status/enable bits; the CPU execution path calls `interrupts_process` after instructions to actually service pending interrupts.
- Risks: the “interrupts raised” accounting is not purely “raised by hardware” because `interrupts_process` increments it on taken interrupts and `interrupts_raise` increments it manually; priority is driven by `interrupt_order`, but only identity ordering is visible here; pending-mask logic assumes interrupt count fits the underlying bitmask width.
- Study notes: SWI and illegal-instruction interrupts are treated specially and bypass normal masking; bootstrap reset rewrites vectors into RAM when `cpu_mode == M6811_SMOD`, which materially changes startup behavior.
