## `sources/binutils-gdb/sim/frv/sim-if.c`
- Purpose: FR-V simulator front door. `sim_open` builds a `SIM_DESC`, chooses defaults, allocates per-CPU FR-V state, parses options, analyzes the program image, configures CGEN decode/disassembly state, and runs CPU-specific init via `frv_initialize`.
- Important symbols/config: defaults are `STATE_MODEL_NAME(sd) = "fr500"`, `current_alignment = STRICT_ALIGNMENT`, big-endian target order, and fallback memory creation using `FRV_DEFAULT_MEM_SIZE` if the user did not map memory. `free_state` is the local cleanup wrapper that also frees CPU allocations.
- Dependencies: generic sim framework (`sim_state_alloc`, `sim_parse_args`, `sim_config`, `sim_post_argv_init`), BFD/ELF (`bfd_get_arch`, `get_elf_backend_data`, `elf_elfheader(...)->e_flags`), FR-V CGEN glue (`frv_cgen_cpu_open_1`, `frv_cgen_init_dis`, `sim_cgen_disassemble_insn`), and FR-V cache init/term helpers.
- Integration role: bridges generic simulator lifecycle with FR-V-specific CPU descriptors, ELF flags, cache lifetime, and GDB/standalone inferior creation. `sim_create_inferior` also keeps `STATE_PROG_ARGV/ENVP` synchronized with GDB `run`.
- Risks: machine validation is strict and fails non-FRV objects early; ELF flags are copied once into all CPUs and may matter for ISA behavior elsewhere; default memory-at-4 probe assumes address `0` may intentionally stay unmapped; `frv_sim_close` only terminates caches, so full teardown depends on outer sim cleanup calling the right hooks.
- Study notes: follow `frv_options`, `frv_initialize`, and CGEN-generated FR-V decode/semantics to see how `CPU_ELF_FLAGS` and `STATE_ARCHITECTURE(sd)` influence execution.

## `sources/binutils-gdb/sim/frv/sim-main.h`
- Purpose: central FR-V simulator header layering FR-V-specific CPU state and hooks onto the shared sim core.
- Important symbols/config: `WITH_SCACHE_PBB` hard-disables mixed scache/PBB mode; `SIM_ENGINE_HALT_HOOK` maps to `frv_sim_engine_halt_hook`; `SIM_CLOSE_HOOK` maps to `frv_sim_close`; `SIM_CORE_SIGNAL` is overridden to `frv_core_signal`; default memory size is `0x800000`.
- Important state: `struct frv_sim_cpu` conditionally exposes FR-V CPU-private fields when `WANT_CPU_FRVBF` is set, including `FRVBF_CPU_DATA`, register control, VLIW state, instruction/data caches, profiling state, debug state, load/store tracking fields, and cached ELF flags.
- Dependencies: pulls in FR-V opcode/arch/register/cache/profile headers plus CGEN support; most access is via macros like `CPU_REGISTER_CONTROL`, `CPU_INSN_CACHE`, `CPU_ELF_FLAGS`.
- Integration role: this header is the ABI contract between generic sim code and FR-V-specific implementation files. The conditional layout warning in the comment is important: not all translation units see the same struct members.
- Risks: conditional struct layout is fragile; code that assumes full `struct frv_sim_cpu` visibility without `WANT_CPU_FRVBF` can mis-size or mis-access fields. Macro-heavy access also hides side effects and type expectations.
- Study notes: track where `CPU_LOAD_*`, `CPU_RSTR_INVALIDATE`, and `CPU_DEBUG_STATE` are consumed; they are key to FR-V exception recovery and debug return behavior.

## `sources/binutils-gdb/sim/frv/traps.c`
- Purpose: FR-V trap/exception handling, syscall bridging, halt cleanup, and non-excepting/media exception bookkeeping.
- Important symbols/config: `sim_engine_invalid_insn` queues `FRV_ILLEGAL_INSTRUCTION`; `frv_core_signal` maps unaligned accesses to different interrupts depending on `bfd_mach_fr400/fr450`; `frv_itrap`, `frv_mtrap`, `frv_break`, and `frv_rett` implement architected trap instructions and return semantics.
- Dependencies: generic sim engine/halt/signal APIs, host syscall callback layer (`cb_syscall`, `cb_target_to_host_syscall`), BFD line lookup for optional trap register dumps, FR-V register/cache/interrupt helpers, and FPU status definitions from `sim-fpu.h`.
- Integration role: this is the execution-side policy layer above CGEN semantics. It translates hardware events into queued FR-V interrupts, invalidates caches on stop/syscall writes, synchronizes host syscalls with simulated memory, and manages NE/NESR/NEEAR bookkeeping for “non-excepting” loads/stores.
- Risks: behavior is highly machine-specific (`mach` checks for FR400/450/550/full FRV) and easy to regress; NE/NESR logic depends on register implementation bits and can abort if no NESR slot exists; trap dump code uses fixed-size buffers with manual length management; many helpers mutate architectural state indirectly through queued writes.
- Study notes: focus on `frvbf_check_non_excepting_load`, `frvbf_check_recovering_store`, `frvbf_commit`, and `frvbf_fpu_error` for the most architecture-specific behavior. These routines reveal how deferred exceptions and recovery are modeled.

## `sources/binutils-gdb/sim/ft32/ft32-sim.h`
- Purpose: defines the FT32 per-CPU architectural state stored in `CPU_ARCH_DATA`.
- Important symbols/config: hard register numbers are fixed as `FP=29`, `CC=30`, `SP=31`. `struct ft32_cpu_state` carries `regs[32]`, `pc`, instruction/cycle counters, a timer threshold, PM write-port state (`pm_unlock`, `pm_addr`), and an `exception` slot.
- Dependencies: includes `sim/sim-ft32.h` for register numbering visible to other tools and uses `CPU_ARCH_DATA` through `FT32_SIM_CPU(cpu)`.
- Integration role: shared state object for the FT32 interpreter, register accessors, inferior creation, and simulated I/O/program-memory write behavior.
- Risks: state is minimal and interpreter-owned; any new architectural feature likely requires extending this struct and coordinating register ABI expectations with GDB.
- Study notes: `next_tick_cycle` and `exception` are present but barely used in the visible code, suggesting unfinished or externally-consumed behavior worth tracing.

## `sources/binutils-gdb/sim/ft32/interp.c`
- Purpose: full interpreter for FT32, including memory model, instruction decode/execute loop, register accessors, simulator open/create hooks, and some simulated I/O devices.
- Important symbols/config: `RAM_BIAS` maps FT32 Harvard RAM into unified sim address space; `ft32_align` enforces FT32’s silent address alignment rules; `cpu_mem_read/write` implement RAM plus special I/O addresses such as console I/O, PM write port unlock, cycle timer, debug write, and exit trap at `0x1fffc`.
- Dependencies: sim core memory APIs, BFD start address loading, FT32 opcode field definitions from `opcode/ft32.h`, FT32 shortcode decode for `bfd_mach_ft32b`, and generic event queue handling.
- Integration role: `step_once` is the central behavioral model. It fetches, optionally decompresses shortcodes, handles the breakpoint encoding (`call 8`), decodes fields, executes one of many instruction classes, updates `pc/cycles/num_i`, and cooperates with `sim_events_tick/process`. `sim_open` wires register and PC callbacks for GDB.
- Risks: many operations trust hardware-defined behavior without defensive checks. Division/modulo paths do not visibly guard all zero-divisor cases. I/O decoding is ad hoc and part of the architectural ABI for bare-metal programs. `sim_create_inferior` computes `addr` but never calls `ft32_pc_set`; it sets `SP` to the BFD start address instead, which may be intentional for FT32 runtime conventions but is worth verifying.
- Study notes: examine `FT32_PAT_*` constants in `opcode/ft32.h` alongside `step_once`; that is the real decode contract. The FFU op block also embeds libc-like helpers (`strcmp`, `memcpy`, `strlen`, `memset`, `stpcpy`, `streamout`) as single instructions.

## `sources/binutils-gdb/sim/ft32/local.mk`
- Purpose: Automake fragment for building the FT32 simulator library and standalone runner.
- Important symbols/config: `%C%_libsim_a_LIBADD` links common sim objects, hardware-device stubs, `interp.o`, and `sim-resume.o`; `nodist_%C%_libsim_a_SOURCES` uses generated `modules.c`; standalone `run` links `nrun.o`, `libsim.a`, and common sim libs.
- Dependencies: relies on top-level sim make variables such as `SIM_NEW_COMMON_OBJS`, `SIM_HW_DEVICES`, `SIM_COMMON_LIBS`, and generated `hw-config.h`.
- Integration role: selects the FT32 interpreter implementation as the target-specific execution engine inside the generic sim build.
- Risks: build behavior depends heavily on inherited make variables; overriding `modules.o` is necessary to avoid incorrect wildcard pickup from `common/modules.c`.
- Study notes: compare with other targets’ `local.mk` files to see the standard simulator packaging pattern.

## `sources/binutils-gdb/sim/ft32/sim-main.h`
- Purpose: minimal FT32 sim umbrella header.
- Important symbols/config: only includes `sim-basics.h` and `sim-base.h`; no FT32-specific hooks or state live here.
- Dependencies: generic sim framework only.
- Integration role: used so FT32 sources can include a target-local `sim-main.h` while still following the shared simulator include convention.
- Risks: none in isolation; most FT32-specific definitions live elsewhere (`ft32-sim.h`).
- Study notes: this file exists mainly for target consistency, not behavior.

## `sources/binutils-gdb/sim/gdbinit.in`
- Purpose: convenience GDB startup commands for simulator debugging.
- Important symbols/config: sets breakpoints on `sim_io_error`, `sim_core_signal`, and `cgen_rtx_error`; defines `dump` as `set sim_debug_dump ()`.
- Dependencies: assumes simulator or CGEN ports expose those symbols/functions; comments acknowledge `cgen_rtx_error` may be absent.
- Integration role: developer tooling rather than runtime code. Helps inspect simulator failures and register dumps during GDB sessions.
- Risks: `dump` requires a simulator-provided `sim_debug_dump` symbol; missing symbols produce startup warnings on some ports.
- Study notes: useful when tracing trap and memory-fault paths in the FR-V or H8 interpreters.

## `sources/binutils-gdb/sim/h8300/compile.c`
- Purpose: large hand-written H8/300-family interpreter covering decode, execution, memory/register models, syscall shims, simulator lifecycle, and target-specific options.
- Important symbols/config: global mode flags `h8300hmode`, `h8300smode`, `h8300sxmode`, `h8300_normal_mode` drive decode availability, register width, memory size, vector layout, and syscall ABI. `nib_indices` plus sorted opcode table accelerate decode. Memory sizes come from `H8300*_MSIZE`.
- Dependencies: opcode tables from `opcode/h8300.h`, sim core APIs, BFD for machine/start-address discovery, host callback syscalls, target-local state/macros in `h8300-sim.h`, and generated/common sim option infrastructure.
- Integration role: `decode` converts raw bytes into `decoded_inst` using nibble-pattern matching and addressing-mode normalization. `step_once` executes the instruction and updates flags, delayed branches, stats, timing, and PC. `sim_open`, `sim_load`, and `sim_create_inferior` bridge this interpreter into the generic simulator/GDB lifecycle.
- Risks: this file is architecture-critical and very stateful. Global mode flags make behavior process-wide, not per-simulator instance. Memory access mostly uses in-memory arrays/macros rather than generic sim core accessors, so bounds/masking semantics are target-local. There are many legacy/manual ABI encodings for syscalls, command-line injection, trap vectors, and flag handling. `free_state` notes it does not free CPU buffers, implying leak potential or external ownership assumptions.
- Study notes: start with `set_h8300h`, `init_pointers`, `decode`, `fetch/store`, then `step_once`. The instruction cases show where architecture extensions were layered over time. `sort_opcodes_and_setup_nibble_indices` is the main decode-speed optimization.

## `sources/binutils-gdb/sim/h8300/h8300-sim.h`
- Purpose: core H8/300 target header defining simulator-visible architectural state, operand/addressing abstractions, memory sizing, and register numbering.
- Important symbols/config: memory sizes `H8300_MSIZE`, `H8300H_MSIZE`, `H8300S_MSIZE`; `enum h8_regnum` includes GRs, CCR/PC/EXR, timing counters, MAC regs, SBR/VBR, and `ZERO_REGNUM`; `enum h8_typecodes` describes decoded addressing modes.
- Important state: `ea_type` and `decoded_inst` are the decode/execution interchange types. `struct h8300_sim_cpu` stores register file, PC, MAC flags, delayed branch state, argv copy, raw memory buffer, and address mask. `struct h8300_sim_state` currently only adds `memory_size` and optional stats.
- Dependencies: consumed heavily by `compile.c`; depends on opcode type names like `struct h8_opcode` and `O_LAST` being available where needed.
- Integration role: this is the local ABI between decode/execution code and simulator framework, especially around register numbering and operand encoding.
- Risks: comments admit memory sizing is “ugly” and should be configurable; `H8300_SIM_CPU(sd)` macro parameter is named like a descriptor but actually expects a CPU pointer, which is easy to misuse.
- Study notes: the local exit-status macros (`SIM_WIFEXITED`, etc.) explain how `_exit` is detected in `sleep` handling.

## `sources/binutils-gdb/sim/h8300/local.mk`
- Purpose: Automake fragment for the H8/300 simulator.
- Important symbols/config: packages `compile.o` as the target-specific interpreter, links common sim objects and `sim-resume.o`, generates `libsim.a`, and builds standalone `run`.
- Dependencies: same shared sim build variables/patterns as FT32.
- Integration role: declares H8/300’s interpreter-based simulator as a noinst library and standalone runner within the sim build.
- Risks: same wildcard/module-generation caveat as other targets; `modules.o` override prevents accidental use of the common generated module source.
- Study notes: nearly identical to FT32’s build fragment except for the target object list, which highlights how standardized the per-target packaging is.

## `sources/binutils-gdb/sim/h8300/sim-main.h`
- Purpose: minimal target-local umbrella header for H8/300.
- Important symbols/config: only includes `sim-basics.h` and `sim-base.h`.
- Dependencies: generic sim framework.
- Integration role: provides the conventional target-local include name used by H8/300 simulator sources.
- Risks: none directly.
- Study notes: behaviorally empty; all real target definitions are in `h8300-sim.h`.

## `sources/binutils-gdb/sim/h8300/writecode.c`
- Purpose: standalone code generator that reads the H8 opcode table and emits a large switch-based simulator core.
- Important symbols/config: `h8_opcodes_sorted[PTWO][MAXSAME]` groups opcodes by first-byte nibble pattern; helper arrays (`nibs`, `imm3`, `breg`, `wreg`) encode extraction templates; `table[]` maps mnemonic names to code-emission callbacks and flag epilogues.
- Dependencies: `opcode/h8300.h` with `DEFINE_TABLE`/`INSIM`, standard I/O, and generator-local emission helpers.
- Integration role: historical/auxiliary tooling rather than the active interpreter in `compile.c`. It codifies a template-driven way to emit per-opcode execution code from the shared opcode table.
- Risks: very old K&R-style C, string-based code emission, fixed array limits (`MAXSAME`), and direct mutation of opcode-table metadata (`sorted_key`, `length`). Easy to bit-rot if opcode table conventions change.
- Study notes: useful for understanding the provenance of the hand-written interpreter structure in `compile.c`; many emitted behaviors mirror logic now maintained directly in source.

## `sources/binutils-gdb/sim/igen/filter.c`
- Purpose: ordered set implementation for comma-separated “filter” flags used by the IGEN generator.
- Important symbols/config: internal `struct _filter { char *member; filter *next; }`; `filter_parse` inserts sorted unique members from a CSV string; `filter_add` merges two sorted lists; query helpers include `filter_is_subset`, `filter_is_common`, `filter_is_member`, `is_filtered_out`, `filter_next`, and `dump_filter`.
- Dependencies: `misc.h` allocation macros (`ZALLOC`, `NZALLOC`), `lf` output abstraction, and standard C string routines.
- Integration role: foundational utility used throughout generator code to track instruction field-name sets, cache rule applicability, and selection logic.
- Risks: no free/destructor API is visible, so generated tooling likely leaks these short-lived structures; sorted-list semantics depend on all constructors preserving order; `filter_parse` repeatedly calls `strlen`/`strchr` and is optimized for simplicity, not scale.
- Study notes: `is_filtered_out` is effectively the inverse of subset membership for CSV strings and is used as a convenient higher-level predicate.

## `sources/binutils-gdb/sim/igen/filter.h`
- Purpose: public interface for the IGEN filter set utility.
- Important symbols/config: declares opaque `filter`, parsing/merge/query helpers, `is_filtered_out`, `filter_next`, and `dump_filter`.
- Dependencies: `lf.h` for debug dumping.
- Integration role: used by generator subsystems to reason about field-name/tag sets without exposing list internals.
- Risks: comments say “strict subset” but implementation in `filter_is_subset` accepts equality; callers need to trust code, not wording.
- Study notes: the API assumes empty filter equals `NULL`, which simplifies callers but makes ownership/lifetime invisible.

## `sources/binutils-gdb/sim/igen/filter_host.c`
- Purpose: host utility to shorten filenames for traces/logging by stripping directory prefixes.
- Important symbols/config: `filter_filename` scans until `'\0'` or `':'`, updating `last` after each `/`, then returns the basename-like suffix.
- Dependencies: only `filter_host.h`.
- Integration role: host-side cosmetic helper for trace output, likely to keep generated diagnostics shorter.
- Risks: treats `:` as a terminator, which is helpful for `file:line` strings but could truncate uncommon path formats.
- Study notes: there is no allocation; returned pointer aliases the input string.

## `sources/binutils-gdb/sim/igen/filter_host.h`
- Purpose: declaration header for host-side filename filtering.
- Important symbols/config: exports `filter_filename`.
- Dependencies: none beyond standard inclusion.
- Integration role: tiny interface shared by host-side IGEN code.
- Risks: none directly.
- Study notes: trivial, but part of the generator-side utility split between target-neutral set logic and host formatting helpers.

## `sources/binutils-gdb/sim/igen/gen-engine.c`
- Purpose: emits the generated simulator engine run loop(s) for IGEN-produced simulators.
- Important symbols/config: `print_engine_issue_prefix_hook`/`postfix_hook` conditionally emit `ENGINE_ISSUE_*_HOOK` calls. `print_run_body` generates different loop bodies for two major configurations: non-SMP vs SMP, each optionally with icache and semantic-icache support.
- Dependencies: generator infrastructure (`lf`, `table`, `igen`, `gen-*`, `ld-*`) plus global `options` describing codegen mode, instruction size, icache, SMP, multi-sim naming, and NIA policy.
- Integration role: this file generates the central `run` function declaration/definition for simulators built by IGEN. It stitches together instruction fetch, decode dispatch, optional icache lookup/fill, semantic execution, PC update, and event processing.
- Risks: codegen complexity is configuration-driven and branchy; only `generate_calls` is implemented, while jump-threaded mode errors out. Some paths assume `nia_is_cia_plus_one`; other NIA modes are rejected. SMP and icache cases are separate templates and easy to diverge.
- Study notes: read alongside generated output to see how abstract options map to concrete run loops. The comments embedded in emitted code are unusually explanatory and worth following.

## `sources/binutils-gdb/sim/igen/gen-engine.h`
- Purpose: interface for engine code generation.
- Important symbols/config: declares `gen_engine_h`, `gen_engine_c`, and `print_engine_run_function_header`.
- Dependencies: generator type definitions such as `gen_table`, `insn_table`, `cache_entry`, and `function_decl_type`.
- Integration role: lets other generator passes request engine declarations and definitions.
- Risks: none directly; it is a thin declaration header.
- Study notes: useful as the entry point list for engine generation.

## `sources/binutils-gdb/sim/igen/gen-icache.c`
- Purpose: emits instruction-cache data structures and helper functions for IGEN-generated simulators, including field extraction and optional semantic execution on icache fill.
- Important symbols/config: `print_icache_extraction` is the core policy function deciding whether a value is a `scratch_value`, `compute_value`, or `cache_value`, and whether it becomes a local declaration, macro define, or cache member access. `print_icache_body` emits extraction/fill logic. `print_icache_struct` builds the per-format `union crack` layout inside the cache entry type.
- Dependencies: same generator stack as `gen-engine.c`, especially filter-set utilities, instruction/field metadata, cache rules, and global `options` (`gen.icache`, `gen.direct_access`, `gen.semantic_icache`, `gen.insn_in_icache`).
- Integration role: this is the bridge between static instruction metadata and runtime icache layout. It determines what decoded fields are cached, recomputed, or exposed as direct macros, and it emits the decode-to-icache functions used by generated engines.
- Risks: highly coupled to naming conventions and filter-set matching. Constant-field optimization paths are subtle, especially for boolean opcode bits and expanded instructions. Direct-access mode relies on temporary `#define`/`#undef` emission, which is powerful but fragile.
- Study notes: start with `print_icache_struct`, then `print_icache_body`, then `print_icache_function`. The distinction between `cache_rules` covering explicit entries and default caching of uncovered fields is central.

## `sources/binutils-gdb/sim/igen/gen-icache.h`
- Purpose: declarations for icache code-generation helpers.
- Important symbols/config: defines `icache_decl_type` (`declare_variables`, `define_variables`, `undef_variables`) and `icache_body_type` bitflags controlling whether values come from icache, go into icache, both, or bypass icache entirely.
- Dependencies: relies on generator types like `insn_entry`, `opcode_bits`, `insn_opcodes`, `cache_entry`, and `function_entry_handler`.
- Integration role: shared contract for icache-structure emission, icache body emission, decode helper declarations/definitions, and internal icache support functions.
- Risks: `icache_body_type` mixes bitflag and enum-style usage; callers must respect intended combinations like `both_values_and_icache`.
- Study notes: this header gives the vocabulary needed to read `gen-icache.c`; the names map directly onto the generator’s extraction/fill phases.
