## `sources/binutils-gdb/sim/ppc/hw_opic.c`
- Purpose: psim device model for an OpenPIC/MPIC-style interrupt controller, covering external sources, per-CPU delivery, timers, IPIs, and register-level MMIO decoding.
- Important symbols: `hw_opic_device` is the full controller state; `opic_interrupt_source` and `opic_interrupt_destination` track pending/in-service routing; `opic_timer` ties timer registers to the event queue; `decode_opic_address` maps MMIO offsets to `opic_register` enums.
- Configuration/dependencies: depends heavily on `device_table.h` APIs for device-tree properties (`reg`, `interrupt-ranges`, `timer-frequency`, `vendor-identification`), attach-address translation, interrupt port decoding, and event scheduling. SMP width comes from `/openprom/options/smp`.
- Integration role: exports `hw_opic_device_descriptor`; receives external IRQs on `"irq"` input ports, raises `"intr"` and `"init"` output ports to processors, and services guest MMIO reads/writes for OpenPIC registers.
- Notable behavior: initialization tolerates leading invalid `reg` entries to handle PCI config-space quirks; timers are modeled via scheduled callbacks; ACK/EOI logic tracks current pending vs current in-service interrupt per destination.
- Risks/study notes: delivery fairness is explicitly biased toward CPU 0 (`find_lowest_dest` FIXME); timer code stores inhibited state in a mixed `base_count`/`count` scheme that is subtle; multicast/IPI/timer sources force certain polarity/trigger semantics; invalid register accesses hard-fail with `device_error`.

## `sources/binutils-gdb/sim/ppc/hw_pal.c`
- Purpose: small “glue logic” device exposing firmware-oriented simulator controls: reset, CPU ID/count, synthetic interrupt injection, and console FIFO/status registers.
- Important symbols: register offsets in the `hw_pal_*` enum; `hw_pal_device` holds one-byte input/output buffers plus an attached `disk` pointer; `scan_hw_pal` and `write_hw_pal` bridge to host stdio.
- Dependencies: uses `device_table.h`, `cpu.h`, and simulator I/O helpers like `sim_io_read_stdin`, `sim_io_write_stdout`, `cpu_halt`, `device_interrupt_event`.
- Integration role: device-tree MMIO endpoint and also a `device_instance` implementation for stream-style access; interrupt output ports are `"int"` for up to `MAX_NR_PROCESSORS`.
- Risks/study notes: MMIO accesses ignore most width/alignment rules described in the header comment and mostly operate on `unsigned_1`; interrupt writes treat `byte[0]` as port and `byte[1]` as level, so endianness/width assumptions matter; `disk` is stored on attach but unused in this file.

## `sources/binutils-gdb/sim/ppc/hw_phb.c`
- Purpose: PCI Host Bridge model translating Open Firmware `ranges`/PCI unit addresses into parent-bus mappings, plus PCI-side attach, MMIO, and DMA behavior.
- Important symbols: `phb_space` describes one PCI address space map (`memory`, `I/O`, `config`, `special`); `hw_phb_init_address` parses `ranges`; `hw_phb_unit_decode` / `hw_phb_unit_encode` convert textual PCI addresses; `hw_phb_address_to_attach_address` resolves relocatable addresses via `assigned-addresses`.
- Dependencies: uses `device_table.h`, `hw_phb.h`, `corefile.h`; relies on Open Firmware properties `#address-cells = 3`, `#size-cells = 2`, and `ranges`.
- Integration role: bridge device exporting both `"phb"` and `"pci"` descriptors; parent bus accesses are mapped into child PCI core maps, while child device attachments populate those maps with `core_attach`.
- Notable behavior: only 32-bit attach addresses/sizes are supported in practice; DMA into the bridge’s own mapped PCI memory is rejected and otherwise forwarded upward to the parent bus.
- Risks/study notes: config space is intentionally not really implemented; `set_hh_hh` writes `cells[2]` instead of `cells[1]`, which looks suspicious for 64-bit address handling; many documented PCI features are left unimplemented (interrupt-ack, special cycles, aliased ranges, CHRP extras).

## `sources/binutils-gdb/sim/ppc/hw_phb.h`
- Purpose: small shared definitions for the PCI host bridge model.
- Important symbols: `hw_phb_spaces` enumerates bridge-visible spaces (`memory`, `I/O`, `config`, `special`); `hw_phb_decode` extends attach types with `normal`, `subtractive`, and `master-abort` decode modes.
- Integration role: included by `hw_phb.c` and likely PCI-facing code to keep attach-space/decode-mode constants aligned.
- Risks/study notes: `hw_phb_decode` is tied numerically to `attach_callback`; that coupling means attach-type enum ordering outside this header matters.

## `sources/binutils-gdb/sim/ppc/hw_register.c`
- Purpose: dummy initialization device that writes initial CPU register values from device-tree properties.
- Important symbols: `do_register_init` recursively walks properties from oldest to newest effect by recursing on `device_next_property` before applying the current property; `register_init_data_callback` seeds traversal from the first property.
- Dependencies: `device_table.h`, `psim.h`, and `psim_write_register`.
- Integration role: typically under `/openprom/init`; property names like `pc` or `0.pc` initialize all CPUs or a specific CPU.
- Risks/study notes: property ordering is semantically important; invalid register names call `error`. The recursion assumes property lists are reasonably small.

## `sources/binutils-gdb/sim/ppc/hw_sem.c`
- Purpose: optional SysV semaphore-backed device exposing a 3-register lock/unlock/count interface to the guest.
- Important symbols: `hw_sem_device` stores key, semaphore id, initial value, and mapped physical base; `hw_sem_init_data` creates or opens the semaphore; `hw_sem_io_read_buffer` performs GETVAL / lock (`semop -1`) / unlock (`semop +1`) depending on offset.
- Configuration/dependencies: compiled only with `HAVE_SYSV_SEM`; requires `key` and `value` properties and a `reg` mapping; uses `<sys/ipc.h>`, `<sys/sem.h>`.
- Integration role: device descriptor `"sem"` lets guest software synchronize with a host SysV semaphore.
- Risks/study notes: attach callback checks `if (nr_bytes == 12) error("invalid size")`, which looks inverted given the documented 12-byte layout; all accesses must be 4-byte aligned/4 bytes wide; comments say reads return current/resulting count, but there is no write handler at all.

## `sources/binutils-gdb/sim/ppc/hw_shm.c`
- Purpose: optional SysV shared-memory-backed MMIO window that maps host shared memory directly into simulated address space.
- Important symbols: `hw_shm_device` tracks base, length, key, shm id, attached host pointer; `hw_shm_init_data` parses `key` and `reg`, calls `shmget` + `shmat`; read/write callbacks memcpy between guest buffers and `shm_address`.
- Configuration/dependencies: compiled only with `HAVE_SYSV_SHM`; requires `key` and `reg`; uses `<sys/ipc.h>` and `<sys/shm.h>`.
- Integration role: lets the guest exchange raw bytes with host processes through shared memory.
- Risks/study notes: range checking is effectively absent in read/write callbacks despite comments questioning it; the `reg` parsing logic is awkward and only supports single-celled ranges robustly; attach callback validates nonzero size but does not store anything.

## `sources/binutils-gdb/sim/ppc/hw_trace.c`
- Purpose: dummy device that applies trace-option properties to the simulator when explicitly ioctl’d.
- Important symbols: `hw_trace_ioctl` handles `device_ioctl_set_trace` by iterating all properties and calling `trace_option(name, value)`.
- Dependencies: `device_table.h`, `va_list`, simulator trace-option infrastructure.
- Integration role: likely under `/openprom/trace`; bridges device-tree properties or shorthand CLI trace options into runtime trace flag updates.
- Risks/study notes: unsupported ioctl requests call `device_error`; no init hook means trace application is deferred to whoever issues the ioctl.

## `sources/binutils-gdb/sim/ppc/hw_vm.c`
- Purpose: lazy virtual-memory growth device for user-mode simulation, handling faults on unmapped heap/stack pages by attaching raw memory dynamically.
- Important symbols: `hw_vm_device` tracks stack and heap bounds; `hw_vm_init_address_callback` installs itself as fallback memory handler; `hw_vm_add_space` grows stack downward or heap upward; `hw_vm_ioctl` handles `device_ioctl_break`.
- Dependencies: `device_table.h`, `cpu.h`, signal constants, raw-memory attach/DMA helpers.
- Integration role: in user simulation modes, children pre-map text/data and `hw_vm` catches later unmapped accesses to allocate anonymous zero-filled pages or SIGSEGV the CPU.
- Risks/study notes: heap growth is controlled by `break` ioctl but actual attachment only occurs on later access; stack/heap boundary enforcement is minimal and entirely property-driven; invalid accesses with no `processor` just return 0 silently.

## `sources/binutils-gdb/sim/ppc/idecode_branch.h`
- Purpose: macro helpers for generated branch instruction semantics.
- Important symbols: `UPDATE_LK` writes `LR` with `cia + 4` when `update_LK`; `BRANCH(ADDRESS)` computes `nia` as absolute or relative using `update_AA`, masking through `IEA_MASKED`.
- Dependencies: assumes generated semantic context with `processor`, `cia`, `nia`, `LR`, `update_LK`, `update_AA`, and trace macros.
- Integration role: included into generated instruction semantics to keep branch pseudocode compact and uniform.
- Risks/study notes: pure macro interface means hidden variable dependencies are large; semantics differ with 32/64-bit mode via `ppc_is_64bit(processor)`.

## `sources/binutils-gdb/sim/ppc/idecode_expression.h`
- Purpose: macro library for generated ALU, CR, FPSCR, and memory-access expressions used by instruction semantics.
- Important symbols: `ALU_BEGIN`/`ALU_END`, `ALU_ADD`, logical ops, `CR_COMPARE`, `MEM`/`STORE`, `FPSCR_BEGIN`/`FPSCR_END`, plus optional includes for Altivec/E500 expressions.
- Dependencies: heavy dependence on generated semantic scope and register macros (`XER`, `CR`, `FPSCR`, `MSR`, `processor`, `cia`, bitfield macros). Behavior is specialized at compile time by `WITH_TARGET_WORD_BITSIZE`.
- Integration role: central abstraction layer translating PowerPC pseudocode into portable C while still allowing dead-code elimination after macro expansion.
- Risks/study notes: macros are dense and side-effect-sensitive; 32-bit vs 64-bit behavior diverges significantly; comments explain the compile-time optimization strategy, which is essential for reading generated semantics.

## `sources/binutils-gdb/sim/ppc/idecode_fields.h`
- Purpose: generated-semantic convenience macros for instruction fields, architectural mode checks, reservations, register aliases, and label synthesis.
- Important symbols: `NIA`, `CIA`, `RESERVE*`, `IEA`, `EXTS`, split-field helpers like `SPR_5_9_`, `TO_0_`, `BO_0_`, plus `GOTO`/`LABEL` based on `MY_PREFIX`.
- Dependencies: assumes `processor`, decoded field variables, register macros, and utility macros from the simulator core.
- Integration role: lets generated code use names close to the ISA pseudocode while still resolving to C expressions.
- Risks/study notes: many macros are context-sensitive and not self-contained; `real_addr` directly calls VM translation helpers, so memory-side semantics are tightly coupled to the VM layer.

## `sources/binutils-gdb/sim/ppc/igen.c`
- Purpose: the PPC instruction-generator executable that reads decode/cache/instruction tables and emits generated headers/C for semantics, decode, icache, model, support, and itable code.
- Important symbols: global generation knobs (`hi_bit_nr`, `insn_bit_size`, `code`, `generate_expanded_instructions`, `icache_size`, `generate_smp`); `print_function_name`; `gen_*_{h,c}` families; `main` CLI parser driving table loading and file emission.
- Dependencies: build-time tooling only; uses `lf`, `table`, `filter`, `ld-cache`, `ld-decode`, `ld-insn`, and `gen-*` backends.
- Integration role: produces key simulator source files consumed by the runtime build; `local.mk` runs it with the opcode/decode tables.
- Risks/study notes: option parsing is dense and mixes “generation mode” bits; `-I` is repurposed here for include directories, not icache size despite usage text also mentioning icache size elsewhere; some code paths retain historical flags and naming mismatches.

## `sources/binutils-gdb/sim/ppc/igen.h`
- Purpose: shared declarations/constants for the generator and generated-code emission logic.
- Important symbols: `igen_code` bitmask enum for calls vs jumps, icache, direct access, semantic duplication; function signature macros (`ICACHE_FUNCTION_FORMAL`, `SEMANTIC_FUNCTION_FORMAL`); extern globals controlling generation.
- Dependencies: used across `igen.c` and generator backend files.
- Integration role: establishes the generator’s configuration ABI and the template-dependent function prototype strings used while writing C code.
- Risks/study notes: many “string macro” signatures depend on the mutable global `code`, so output shape is globally stateful rather than explicitly parameterized.

## `sources/binutils-gdb/sim/ppc/inline.c`
- Purpose: translation unit that conditionally `#include`s many simulator `.c` files to realize the project’s inline-module strategy.
- Important symbols: sequence of `#if (... & INCLUDE_MODULE) #include "foo.c"` blocks for bits, endian, icache, core, vm, model, device, semantics, idecode, etc.
- Dependencies: `defs.h`, `std-config.h`, and `inline.h`; compile-time inline policy macros like `BITS_INLINE`, `CORE_INLINE`.
- Integration role: provides one place where “inlined” module implementations are materialized, enabling static/inline cross-module compilation strategies.
- Risks/study notes: build behavior depends strongly on preprocessor configuration; debugging symbol ownership and ODR-like issues are harder because `.c` files are textually included.

## `sources/binutils-gdb/sim/ppc/inline.h`
- Purpose: macro framework controlling whether each simulator subsystem is compiled as normal extern functions, static functions, or inline/static functions.
- Important symbols: `INLINE_*`, `EXTERN_*`, and `STATIC_INLINE_*` macro families for each subsystem (`SIM_ENDIAN`, `BITS`, `CORE`, `VM`, `CPU`, `SEMANTICS`, etc.).
- Dependencies: `ansidecl.h` and many compile-time policy macros such as `*_INLINE`, `INCLUDE_MODULE`, `INLINE_MODULE`, `INLINE_LOCALS`.
- Integration role: the core compile-time ABI contract for psim’s inlining strategy; included broadly by simulator sources.
- Risks/study notes: correctness depends on matching `_FOO_C_` include guards and inline flags; small macro mistakes propagate widely. This file is important for understanding why many sources are written as include-safe `.c` modules.

## `sources/binutils-gdb/sim/ppc/interrupts.c`
- Purpose: implements synchronous exception handling and asynchronous hardware interrupt delivery for the PPC simulator.
- Important symbols: `interrupt_msr`, `interrupt_srr1`, `perform_oea_interrupt`; synchronous handlers such as `data_storage_interrupt`, `program_interrupt`, `system_call_interrupt`; async path via `deliver_hardware_interrupt`, `schedule_hardware_interrupt_delivery`, `external_interrupt`, `decrementer_interrupt`.
- Dependencies: `cpu.h`, `idecode.h`, `os_emul.h`, event queue APIs, many MSR/SRR/DSISR/DAR register macros.
- Integration role: central interrupt/exception engine bridging CPU execution, OS emulation, and event-driven device interrupts.
- Notable behavior: user/virtual environments usually translate faults into `cpu_error` or OS-emulation syscalls, while operating environment performs full OEA state save and vector dispatch.
- Risks/study notes: many switch arms intentionally fall through after calling `cpu_error`/`cpu_restart`, so understanding that those likely do not return is essential; external interrupts are level-sensitive while decrementer interrupts are edge-like and one-shot.

## `sources/binutils-gdb/sim/ppc/interrupts.h`
- Purpose: declarations and documentation for interrupt reasons, pending-state bits, and interrupt entry points.
- Important symbols: `storage_interrupt_reasons`, `program_interrupt_reasons`, pending-bit enum, and `interrupts` struct with `delivery_scheduled` plus `pending_interrupts`.
- Integration role: public interface between CPU/model/device code and `interrupts.c`.
- Risks/study notes: comments clearly separate synchronous vs asynchronous interrupt contracts; callers must remember to invoke `check_masked_interrupts` after MSR changes.

## `sources/binutils-gdb/sim/ppc/ld-cache.c`
- Purpose: loader for cache-rule tables used by `igen` when generating field extraction and icache handling.
- Important symbols: `cache_type_map`, `append_cache_rule`, `load_cache_table`; optional `MAIN` dump utility.
- Dependencies: `table.h` table parser, `misc.h`, `lf.h`, `dumpf.h`, `ld-cache.h`.
- Integration role: converts textual rule rows into linked `cache_table` records consumed by generator backends and `load_insn_table`.
- Risks/study notes: `hi_bit_nr` is accepted by `load_cache_table` but unused; empty strings become `NULL` for `type_def`/`expression`, so downstream code must interpret nullability correctly.

## `sources/binutils-gdb/sim/ppc/ld-cache.h`
- Purpose: cache-rule data model and API for the instruction generator.
- Important symbols: `cache_rule_type` (`scratch`, `cache`, `compute`) and `cache_table` linked-list nodes with field name, derived name, type, expression, and source `table_entry`.
- Integration role: shared contract between loaders and code generators.
- Risks/study notes: comments define the semantic meaning of each rule type across icache fill vs semantic execution, which is necessary context when reading generated decode/semantic code.

## `sources/binutils-gdb/sim/ppc/ld-decode.c`
- Purpose: loader for instruction-decode rule tables controlling how `igen` chooses opcode fields and decode code shape.
- Important symbols: `decode_type_map`, `decode_gen_map`, `force_decode_gen_type`, `load_decode_table`; optional `MAIN` dumper.
- Dependencies: `table.h`, `misc.h`, `lf.h`, `dumpf.h`, `ld-decode.h`.
- Integration role: parses per-level decode expansion rules that later drive `ld-insn.c` tree construction and codegen style (`array`, `switch`, `goto-switch`, etc.).
- Risks/study notes: `op_options` is overloaded and parsed through multiple name maps; override mode via `force_decode_gen_type` can silently replace file-specified generation strategy.

## `sources/binutils-gdb/sim/ppc/ld-decode.h`
- Purpose: declarations and extensive format documentation for decode-rule tables.
- Important symbols: `decode_special_type`, `decode_gen_type`, and `decode_table` fields like `first`, `last`, `force_*`, `special_mask/value/constant`.
- Integration role: shared schema for decode-table loading and instruction-tree expansion.
- Risks/study notes: comments are crucial because the textual table format is nontrivial; special-case rules only make sense when combined with `ld-insn.c` expansion logic.

## `sources/binutils-gdb/sim/ppc/ld-insn.c`
- Purpose: loader/parser/expander for PPC instruction tables, including instruction formats, function entries, model metadata, include expansion, and opcode-tree construction.
- Important symbols: `parse_insn_format`, `load_insn_table`, `insn_table_insert_insn`, traversal helpers, `insn_table_find_opcode_field`, `insn_table_expand_insns`; global model lists (`models`, `model_macros`, etc.).
- Dependencies: `table`, `filter`, `filter-ppc`, `ld-decode`, `ld-cache`, `igen`; optional `MAIN` dump tooling.
- Integration role: core front-end for `igen`, transforming `.igen` tables into sorted instruction lists and recursive decode trees.
- Notable behavior: instruction formats are parsed from `"bit.value"` comma lists into linked `insn_field`s and a per-bit lookup table; includes can inject more table content; model records are interleaved in the same input stream.
- Risks/study notes: sorting uses `fields->value`, so constant-field encoding is semantically important; many globals make the loader stateful; parsing is strict and aborts on malformed table syntax.

## `sources/binutils-gdb/sim/ppc/ld-insn.h`
- Purpose: data structures and APIs for parsed instructions, opcode fields, model metadata, and decode trees.
- Important symbols: `insn_field`, `insn_fields`, `opcode_field`, `insn_bits`, `insn`, `model`, `insn_table`; field-index enums for instruction/model/include/cache table rows.
- Integration role: central shared type layer between loaders (`ld-insn.c`), generators, and dump/debug tools.
- Risks/study notes: many structures are linked lists or recursive trees intended for code generation, not runtime execution; field-index enums encode the implicit column layout of `.igen` tables.

## `sources/binutils-gdb/sim/ppc/lf-ppc.c`
- Purpose: PPC-specific helper for printing C code through the `lf` line-numbered output stream while rewriting bit-field syntax.
- Important symbols: `lf_print__c_code` converts `{XX:YY}`-style bitfield references into `_XX_YY_` tokens and suppresses indentation for preprocessor lines.
- Dependencies: `lf.h`, `lf-ppc.h`, ctype/string/stdio helpers.
- Integration role: generator-side formatting helper used when emitting C from table-driven code fragments.
- Risks/study notes: unmatched `{...}` bit-field markers hard-error; transformation is purely lexical, so unusual source text may be rewritten unexpectedly.

## `sources/binutils-gdb/sim/ppc/lf-ppc.h`
- Purpose: declaration header for the PPC-specific `lf_print__c_code` helper.
- Important symbols: single prototype for `lf_print__c_code`.
- Integration role: lightweight interface used by generator backends that need PPC-specific code-fragment printing.
- Risks/study notes: header comment notes it should eventually be replaced by a more generic table printer.

## `sources/binutils-gdb/sim/ppc/local.mk`
- Purpose: Automake fragment defining how the PPC simulator, generator (`igen`), generated files, device tables, and helper tools are built.
- Important symbols/configuration: `AM_CPPFLAGS_%C%` assembles feature macros; `%C%_libsim_a_LIBADD` lists core/runtime objects; `%C%_libigen_a_*` and `%C%_igen_*` build the generator; `PPC_IGEN_RUN` disables ASan leak detection for `igen`; `stamp-igen`, `stamp-hw`, and `stamp-pk` synthesize generated sources/headers.
- Dependencies: ties together source lists, generated outputs, `@sim_ppc_*@` configure substitutions, and build-vs-host compiler separation (`COMPILE_FOR_BUILD`, `LINK_FOR_BUILD`).
- Integration role: the build orchestration hub for this directory, including code generation from `.igen` tables and auto-generated hardware/package descriptor aggregation.
- Risks/study notes: generated files are first-class build artifacts and many runtime sources depend on them; understanding `stamp-igen` is key to tracing where `icache.c`, `semantics.c`, `idecode.c`, etc. come from.

## `sources/binutils-gdb/sim/ppc/main.c`
- Purpose: standalone `run` front-end for psim: parses options, creates the simulator, initializes stack/environment, runs, and reports termination.
- Important symbols: global `simulation`; host I/O shims (`sim_io_*`), `error`, `zalloc`, SIGINT handler `cntrl_c`, and `main`.
- Dependencies: `psim.h`, `options.h`, `device.h`, `events.h`, BFD/sim headers, host stdio/unistd/fcntl/signal APIs, and `environ`.
- Integration role: executable entry point used by `%C%_run`; also provides host service hooks consumed elsewhere in psim (`sim_io_read_stdin`, `sim_io_error`, etc.).
- Risks/study notes: `CURRENT_STDIO` selects between stdio and raw FD I/O, with nonblocking stdin only in the raw path; `error` exits the process directly after optional trace dump; this file doubles as both launcher and host-runtime shim layer, so it is more than a trivial `main()`.
