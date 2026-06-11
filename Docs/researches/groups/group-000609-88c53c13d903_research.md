## `sources/binutils-gdb/sim/cris/sim-if.c`
Purpose: CRIS simulator front door. It parses CRIS-specific CLI options, analyzes/loads the program image, builds a Linux-like initial memory/stack/env/auxv layout, optionally loads an ELF interpreter, allocates simulator memory regions, initializes CPU state, and provides `sim_open`, `sim_create_inferior`, and disassembly glue.

Important symbols/configuration: `cris_options` defines `--cris-cycles`, `--cris-trace`, `--cris-naked`, `--cris-program-offset`, `--cris-start-address`, `--cris-900000xx`, and `--cris-unknown-syscall`. Global state is mostly file-static: `cris_bare_iron`, `cris_have_900000xxif`, `cris_start_address`, `cris_program_offset`, `cris_unknown_syscall_action`, plus ELF-loader scratch globals `exec_load_addr`, `interp_load_addr`, `interp_start_addr`. Core helpers are `cris_option_handler`, `cris_load_elf_file`, `cris_offset_sections`, `cris_get_progbounds`, `cris_handle_interpreter`, and `cris_disassemble_insn`.

Dependencies: Heavy use of BFD/ELF internals (`elf_tdata`, program headers, section mutation), GNU sim state/macros (`STATE_*`, `sim_*`), CGEN CPU descriptors, and host process state (`environ`). Optional hardware integration is gated by `WITH_HW`.

Integration role: This file bridges generic simulator infrastructure and the CRIS target model. It passes trace/profile flags into per-CPU `cris_sim_cpu`, installs the CRIS disassembler, allocates core regions, sets SP/start PC, and calls `cris_set_callbacks` from `traps.c` so syscalls and pipes use CRIS-specific behavior.

Risks: Many settings are global statics rather than per-`SIM_DESC`, so concurrent instances or reuse across runs are fragile. ELF loading relies on program headers while section offsetting mutates sections/start address separately, so offset semantics are split. Linux emulation is intentionally partial and hardcoded: 8 KiB pages, fixed stack/env locations, fixed interpreter load at `0x40000`, synthetic auxv values, and simplified failure handling around memory writes.

Study notes: The most important control path is `sim_open`. For process startup semantics, study the env/stack block writer and auxv builders (`aux_ent_*`). For loader behavior, compare `cris_load_elf_file` with generic `sim-load.c` and note why CRIS wants PT_LOAD-driven loading.

## `sources/binutils-gdb/sim/cris/sim-main.h`
Purpose: CRIS target-private simulator header. It defines the per-thread and per-CPU data structures that the rest of the CRIS simulator shares.

Important symbols/configuration: `struct cris_sim_mmapped_page` tracks simulator-managed mmap pages as a reverse-sorted linked list. `struct cris_thread_info` stores lightweight thread emulation state: simulated TIDs/PPIDs, signal masks/pending flags, saved CPU contexts, pipe wait markers, scheduling timestamps, and syscall suspension state. `struct cris_sim_cpu` wraps profiling fields, optional interrupt delivery hook, process memory limits (`endmem`, `endbrk`, `stack_low`), thread table, shared signal handlers, syscall bookkeeping, and CPU-model-specific `cpu_data` or placeholder storage. Macros like `CRIS_SIM_CPU`, `CPU_CRIS_MISC_PROFILE`, and `SIM_CORE_SIGNAL` are the main access points.

Dependencies: Includes CGEN/CRIS opcode and simulator headers plus `cris-sim.h`; the `cpu_data` layout depends on which `WANT_CPU_CRISV*` define is active at compile time.

Integration role: This header is the contract between `sim-if.c`, `traps.c`, and CPU-model-specific semantic code. `sim_open` allocates `sizeof(struct cris_sim_cpu)` as extra CPU data, and syscall/signal code in `traps.c` mutates these fields directly.

Risks: Layout is compile-time shape-shifted by `WANT_CPU_*` defines, and comments explicitly warn about bugs if code assumes a stable size/layout beyond the common prefix. Signal/threading support is tightly packed into ad hoc fields rather than abstract APIs, so invariants are distributed across files.

Study notes: Read this before `traps.c`; almost every CRIS runtime behavior there hangs off `cris_sim_cpu` and `cris_thread_info`.

## `sources/binutils-gdb/sim/cris/traps.c`
Purpose: CRIS exception, syscall, signal, mmap, and lightweight threading implementation. It is the target-specific OS personality for `break 13` trap handling and related callbacks.

Important symbols/configuration: Large constant tables define CRIS/Linux syscall numbers, signal numbers/flags, mmap/prot bits, scheduler/rlimit values, errno/open/stat translation maps, and fixed target time/version strings. Key functions are `cris_break_13_handler`, `deliver_signal`, `schedule`/`reschedule`, `create_map`/`unmap_pages`/`is_mapped`, `make_first_thread`, `cris_unknown_syscall`, `cris_pipe_nonempty`, `cris_pipe_empty`, and `cris_set_callbacks`. `TARGET_TIME_MS` uses syscall count as simulated time.

Dependencies: Uses GNU sim callback syscall layer (`cb_syscall`, `CB_TARGET_DEFS_MAP`), core memory helpers (`sim_core_*`), CRIS per-CPU state from `sim-main.h`, host libc/syscalls for fallback behavior, and callback hooks for pipe/time/getpid/stat/open translation.

Integration role: This file supplies the runtime services expected by CRIS Linux/newlib binaries. Generic callbacks handle common syscalls first; when they return `ENOSYS`, CRIS-specific emulation fills in missing pieces like `mmap2`, `clone`, signal handling, `brk`, procfs-ish `readlink`, scheduler/rlimit stubs, and pipe-driven thread blocking. `cris_set_callbacks` installs all target-specific callback tables and hooks.

Risks: Emulation scope is deliberately narrow and test-driven; many valid kernel behaviors still abort or halt. Threading is cooperative and only reschedules at syscalls. Signal handling is simplified: no nested handlers, limited `sigaction` flags, no real queueing, synthetic signal frames, and extensive reliance on saved simulator-side CPU contexts. Memory mapping logic is page-granular, linked-list based, and assumes 8 KiB pages; malformed lengths often abort instead of returning target errors.

Study notes: The central pattern is “generic callback first, CRIS fallback second.” For behavior questions, start in `cris_break_13_handler` and follow the syscall case. The mmap/thread/signal subsystems are self-contained enough to study independently.

## `sources/binutils-gdb/sim/d10v/d10v-sim.h`
Purpose: Main D10V simulator private header. It defines the architectural state model, deferred write-back mechanism, memory layout, sign-extension helpers, and convenience macros used throughout the interpreter and opcode semantics.

Important symbols/configuration: `struct simops` is the generated decode/execute descriptor. `enum _ins_type` and `ins_type_counters` back execution statistics. The write-back queue is `struct slot` plus `SLOT_PEND`, `SLOT_FLUSH`, and related macros; semantics code stages register/control-register writes here and flushes after instruction issue. `struct _state` is the singleton architectural state: GPRs, control registers, held stack pointers, accumulators, trace snapshot, execution flags, and sparse memory segments. Memory geometry is encoded by `IMAP_BLOCK_SIZE`, `DMAP_BLOCK_SIZE`, `SEGMENT_SIZE`, and segment counts. PSW/control-register bit macros and helpers like `INC_ADDR`, `RB/RW/RLW`, `SW/SLW`, and `JMP` are pervasive.

Dependencies: Pulls in D10V opcode definitions, simulator core headers, and optionally includes `endian.c` inline when optimized. A global `State` is declared, not per-CPU.

Integration role: This is the shared substrate for `interp.c` and `simops.c`. Generated opcode handlers read/write through these macros, while the interpreter uses the same state layout for fetch/decode/execute and GDB register access.

Risks: The entire target uses a global singleton `State`, so multi-instance or multi-CPU scaling is effectively absent. Macro-heavy deferred write-back hides side effects and ordering constraints. Memory and register accessors assume the caller respects alignment and addressing rules.

Study notes: Understanding `SLOT_*`, PSW macros, and `State` is mandatory before reading `simops.c`; most opcode functions are short only because these macros encode the real execution model.

## `sources/binutils-gdb/sim/d10v/endian.c`
Purpose: Small endian helper implementation for D10V raw memory/register encoding.

Important symbols/configuration: `get_word`, `get_longword`, `get_longlong`, `write_word`, `write_longword`, and `write_longlong` implement big-endian byte packing/unpacking over byte arrays. `ENDIAN_INLINE` lets the same source be included inline from `d10v-sim.h` or compiled standalone as `endian.o`.

Dependencies: Includes `defs.h`, `sim-main.h` when standalone, and `d10v-sim.h`.

Integration role: All D10V memory/register transfers in `interp.c` and `simops.c` depend on these helpers via macros like `READ_16`, `WRITE_16`, `RW`, and `SLW`.

Risks: Behavior is simple but architecture-specific; callers must already guarantee valid bounds/alignment. The dual inline/compiled inclusion model is convenient but easy to misread if debugging symbol origin.

Study notes: This file is mechanically straightforward; the key takeaway is that D10V simulator state is serialized in big-endian target byte order.

## `sources/binutils-gdb/sim/d10v/gencode.c`
Purpose: Build-time code generator for D10V opcode metadata and stub declarations.

Important symbols/configuration: `write_header` emits `simops.h` prototypes (`OP_<opcode>`). `write_template` emits skeletal opcode handler bodies for manual filling. `write_opcodes` emits `table.c`, populating `struct simops Simops[]` from `d10v_opcodes` and `d10v_operands`. `check_opcodes` prints duplicate opcode warnings during generation.

Dependencies: Consumes opcode tables from `opcode/d10v.h`; output is wired into the build by `local.mk`.

Integration role: The runtime decoder in `interp.c` depends on generated `Simops[]` and handler prototypes. This generator is the source of truth for instruction mask/opcode/operand extraction metadata.

Risks: It assumes operand metadata shape and hardcodes up to three printed operands in the template path. Duplicate opcode detection is only diagnostic to stderr, not fatal. Generated C is format-sensitive and tied to D10V opcode table conventions.

Study notes: Useful for understanding where `simops.h` and `table.c` come from. For decode bugs, compare generated operand triples (`shift,bits,flags`) against `get_operands` in `interp.c`.

## `sources/binutils-gdb/sim/d10v/interp.c`
Purpose: Core D10V interpreter/runtime. It owns the global machine state, memory translation, instruction fetch/decode/dispatch loop, register access for GDB, startup/reset, and statistics reporting.

Important symbols/configuration: Global `State`, `d10v_debug`, `old_segment_mapping`, `OP[]`, `hash_table`, and decode helpers `lookup_hash`, `get_operands`, `do_long`, `do_2_short`, `do_parallel`. Memory translation is implemented by `sim_d10v_translate_*`, `map_memory`, and `xfer_mem`; it models unified/insn/data spaces plus IMAP/DMAP logical mappings. Entry points are `sim_open`, `sim_create_inferior`, `sim_engine_run`, `sim_read`, `sim_write`, `sim_info`, and the register fetch/store hooks.

Dependencies: Uses generated `Simops[]`, D10V target register enums from `sim/sim-d10v.h`, generic simulator lifecycle APIs, BFD start address lookup, and target-newlib syscall mapping. Sparse memory allocation is dynamic per segment.

Integration role: This is the target’s execution engine. It hashes generated opcode descriptors into decode buckets, fetches 32-bit instruction bundles from translated instruction memory, dispatches short/long/parallel forms, manages repeat loops and traps, and exposes state to the generic simulator/GDB interface.

Risks: Architecture state is global, not per-simulator. Memory translation is complex and partly mode-dependent (`old_segment_mapping`), with many silent truncation rules at block boundaries. The decode hash is hand-built once using a static init flag, so table state is process-global. Some comments note that `sim_read`/`sim_write` really should be virtual transfers.

Study notes: The high-value reading order is `sim_open` -> translation helpers -> `step_once`. The interpreter is tightly coupled to `d10v-sim.h` macros and generated opcode tables.

## `sources/binutils-gdb/sim/d10v/local.mk`
Purpose: Automake fragment for building the D10V simulator and its generated sources.

Important symbols/configuration: `libsim.a` is assembled from `interp.o`, generated/common objects, hardware device objects, `endian.o`, `sim-resume.o`, `simops.o`, and `table.o`. `gencode` is declared as a build-time tool and used to produce `simops.h` and `table.c`. `modules.c` is generated after build outputs exist. `run` links `nrun.o`, `libsim.a`, and common simulator libs.

Dependencies: Relies on top-level make variables like `SIM_NEW_COMMON_OBJS`, `SIM_HW_DEVICES`, `LINK_FOR_BUILD`, and `COMPILE_FOR_BUILD`. It explicitly compiles `../opcodes/d10v-opc.c` for the generator.

Integration role: Encodes the target’s codegen pipeline: opcode metadata is generated before compiling the main simulator. It also overrides wildcard/module handling so the correct target-local `modules.c` is used.

Risks: Generated-file ordering matters; stale `simops.h`/`table.c` can mislead manual inspection. The split between host-build (`gencode`) and target-build objects is nontrivial and easy to break when changing build rules.

Study notes: This file explains why `gencode.c`, `simops.h`, and `table.c` exist and why D10V has both generated and handwritten execution code.

## `sources/binutils-gdb/sim/d10v/sim-main.h`
Purpose: Minimal D10V target wrapper header.

Important symbols/configuration: Only includes `sim-basics.h` and `sim-base.h` and guards `SIM_MAIN_H`.

Dependencies: Purely generic simulator headers.

Integration role: Provides the target-local `sim-main.h` include expected by shared conventions, while leaving almost all D10V-specific declarations in `d10v-sim.h`.

Risks: None in isolation; the real content lives elsewhere, so readers may open this first and think the target has no private state header.

Study notes: Treat this as a compatibility shim, not the actual architecture header.

## `sources/binutils-gdb/sim/d10v/simops.c`
Purpose: Handwritten D10V instruction semantics plus optional tracing and newlib-style trap/syscall handling.

Important symbols/configuration: `move_to_cr` enforces PSW/control-register write rules and SP bank switching. Under `DEBUG`, tracing helpers format decoded operands and values using `State.ins_type` and BFD line lookup. The bulk of the file is `OP_<opcode>` functions implementing arithmetic, moves, loads/stores, branches, repeat control, flag ops, accumulator math, traps, and memory alignment checks. `OP_5F00` implements trap behavior, including target-newlib syscalls via host callbacks and direct host libc calls.

Dependencies: Depends heavily on `d10v-sim.h` macros (`SET_GPR`, `ACC`, `RW`, `JMP`, `PSW_*`, `SLOT_*`), generated `simops.h` declarations, BFD for debug line mapping, and callback/newlib syscall interfaces.

Integration role: `interp.c` decodes an instruction to `struct simops`, then calls these handlers. They are the architectural truth for execution, flag setting, exceptions, and trap behavior. The deferred write-back model is encoded here by using `SET_*` macros instead of direct stores.

Risks: Very macro-dense and stateful; correctness depends on deferred slot flushing and on subtle PSW rules in `move_to_cr`. Many instructions enforce legality with simulator halts instead of recoverable faults. Trap 15 mixes host syscalls and callback I/O, so portability and determinism vary across hosts.

Study notes: Start with `move_to_cr`, then skim representative families: ALU (`add`, `sub`), memory (`ld`/`st`), control flow (`bra`, `jmp`, `rep`), and `trap`. The trace helpers are also useful because they encode how operands are interpreted across instruction formats.
