## `sources/binutils-gdb/sim/ppc/gen-idecode.c`
- Purpose/integration: code generator for `idecode.[hc]`, emitting PPC instruction decode tables, switch/goto decoders, run loops, and optional icache-aware execution paths. It depends on generator infrastructure from `lf*`, `table.h`, `ld-*`, `igen.h`, plus sibling generators `gen-icache.h` and `gen-semantics.h`.
- Important symbols/risks/study notes: core emitters are `print_idecode_table`, `print_idecode_switch`, `print_run_until_stop_body`, `print_jump_until_stop_body`, `print_idecode_validate`, `gen_idecode_h`, and `gen_idecode_c`; behavior is heavily gated by global flags like `generate_calls`, `generate_jumps`, `generate_with_icache`, `generate_with_semantic_icache`, `generate_smp`, `generate_expanded_instructions`. Risks are high because decode correctness, event scheduling, FP availability checks, reserved-bit validation, and SMP/icache control flow are all synthesized through string emission rather than typed ASTs.

## `sources/binutils-gdb/sim/ppc/gen-idecode.h`
- Purpose/integration: public interface for the idecode generator, exposing entry points to emit idecode header/source plus the reusable validation code emitter.
- Important symbols/risks/study notes: `gen_idecode_h`, `gen_idecode_c`, and `print_idecode_validate` are the stable hooks other generators use; comments clarify validation includes unchecked constant fields and FP hardware checks. Minimal header logic means most behavior is hidden in `gen-idecode.c`.

## `sources/binutils-gdb/sim/ppc/gen-itable.c`
- Purpose/integration: generates an instruction metadata table (`itable`) and enum indices for all decoded instructions, using `insn_table_traverse_insn`.
- Important symbols/risks/study notes: `gen_itable_h` emits `itable_index` and `itable_info`; `gen_itable_c` emits the table body with format/form/flags/mnemonic/name/file/line. This table is later used by semantic monitoring and diagnostics, so traversal order stability matters for ABI-like enum identity.

## `sources/binutils-gdb/sim/ppc/gen-itable.h`
- Purpose/integration: declaration-only header for the instruction table generator.
- Important symbols/risks/study notes: exports `gen_itable_h` and `gen_itable_c`; no policy lives here, but downstream code assumes generated `itable.h`/`itable.c` exist and stay synchronized.

## `sources/binutils-gdb/sim/ppc/gen-model.c`
- Purpose/integration: generates model-selection support, model-specific timing tables, and optional/default model helper functions for psim’s performance/model layer.
- Important symbols/risks/study notes: `gen_model_h` emits `model_enum`, defaults, extern maps, and function declarations; `gen_model_c` emits model/helper definitions, default fallbacks, per-model `model_time_*` arrays, `model_time_mapping`, `model_name`, and `model_set`. Risks: much of the emitted API is driven by external parsed tables (`models`, `model_functions`, `model_data`, etc.), so missing `function_type` fields or inconsistent model names fail late during generation.

## `sources/binutils-gdb/sim/ppc/gen-model.h`
- Purpose/integration: public prototypes for the model generator.
- Important symbols/risks/study notes: exports `gen_model_h`/`gen_model_c`; all interesting configuration is externalized into parsed model metadata, not this header.

## `sources/binutils-gdb/sim/ppc/gen-semantics.c`
- Purpose/integration: emits per-instruction semantic functions and shared helpers used by decode generation, bridging decode metadata, icache field extraction, tracing, monitoring, and instruction annex code.
- Important symbols/risks/study notes: `print_semantic_function_header`, `print_semantic_declaration`, `print_semantic_definition`, `print_semantic_body`, and `print_idecode_illegal` are the main hooks; `print_semantic_body` handles itrace, validation, issue monitoring, default `nia = cia + 4`, and unimplemented-instruction errors. Risk points are silent coupling to `itable`, `gen-idecode` validation, and cache variable policy (`define_variables` vs `declare_variables`).

## `sources/binutils-gdb/sim/ppc/gen-semantics.h`
- Purpose/integration: documents the supported semantics-generation modes and exports the handlers/helpers used by the generator pipeline.
- Important symbols/risks/study notes: declares `print_semantic_declaration`, `print_semantic_definition`, `print_idecode_illegal`, and `print_semantic_body`; the header comment is important because it defines the intended matrix of uncached/cached/expanded/direct-access modes.

## `sources/binutils-gdb/sim/ppc/gen-support.c`
- Purpose/integration: generates support helper declarations/definitions from parsed support/internal function entries, distinct from instruction semantics.
- Important symbols/risks/study notes: `gen_support_h` walks functions and optionally inlines `support.c`; `gen_support_c` emits bodies with special handling for `internal` functions, which are forced to use semantic-style signatures and must longjmp. Risk: support function ABI depends on metadata fields such as `function_type`, `function_param`, and `insn_flags`.

## `sources/binutils-gdb/sim/ppc/gen-support.h`
- Purpose/integration: prototypes for support code generation.
- Important symbols/risks/study notes: exports `gen_support_h` and `gen_support_c`; no additional constraints beyond the metadata contract enforced in `gen-support.c`.

## `sources/binutils-gdb/sim/ppc/hw_com.c`
- Purpose/integration: runtime model of a simple 16550-like serial device, exposing MMIO register behavior, stream-backed input/output, interrupt signaling, and instance I/O access.
- Important symbols/risks/study notes: `hw_com_device_init_data`, `read_com`, `write_com`, `update_com_interrupts`, and instance callbacks are the core paths; properties include `reg`/`alternate-reg`/`assigned-addresses`, `input-file`, `output-file`, buffering modes, and delays. Risks: FIFO behavior is intentionally simplified, input can block, EOF/carrier handling is approximate, and interrupt logic only models a small register/status subset.

## `sources/binutils-gdb/sim/ppc/hw_core.c`
- Purpose/integration: root “core” device that maps device-tree attachment and DMA requests onto the underlying `core` memory object.
- Important symbols/risks/study notes: `hw_core_init_address_callback`, `hw_core_attach_address_callback`, and DMA callbacks delegate to `core_*` and `core_map_*`; only address space `0` is accepted. This is infrastructure glue, so failures here affect all downstream memory/device mapping.

## `sources/binutils-gdb/sim/ppc/hw_cpu.c`
- Purpose/integration: device-tree wrapper that connects simulator interrupt nets to a specific `cpu` instance.
- Important symbols/risks/study notes: `hw_cpu_init_address` resolves `cpu-nr` to `psim_cpu`, and `hw_cpu_interrupt_event` currently only handles `hw_cpu_external_interrupt` via `external_interrupt`; interrupt ports are declared in `hw_cpu_interrupt_ports`. Risk: most interrupt types listed in the descriptor are not implemented and hard-error if exercised.

## `sources/binutils-gdb/sim/ppc/hw_cpu.h`
- Purpose/integration: shared enum defining CPU interrupt port numbers for `hw_cpu.c` and interrupt wiring.
- Important symbols/risks/study notes: defines `hw_cpu_hard_reset`, `hw_cpu_soft_reset`, `hw_cpu_external_interrupt`, `hw_cpu_machine_check_interrupt`, `hw_cpu_system_management_interrupt`, and `hw_cpu_nr_interrupt_ports`; callers must match this numbering exactly.

## `sources/binutils-gdb/sim/ppc/hw_disk.c`
- Purpose/integration: generic block-device backend for `disk`, `cdrom`, and `floppy`, providing raw I/O plus instance methods used by boot firmware and disk-label logic.
- Important symbols/risks/study notes: `open_disk_image`, `hw_disk_init_address`, raw `hw_disk_io_*` paths, instance `read/write/seek`, and methods `max-transfer`, `block-size`, `#blocks`; it integrates with `pk_disklabel_create_instance`. Risks: size is inferred from file I/O success rather than stat, extended addressing is unsupported, and read-only behavior is name/property driven.

## `sources/binutils-gdb/sim/ppc/hw_eeprom.c`
- Purpose/integration: byte-addressable EEPROM/flash model with command-sequence state machine, time-based programming/erase emulation, persistence hooks, and direct instance access.
- Important symbols/risks/study notes: `hw_eeprom_states`, `read_byte`, `write_byte`, `start_programming_byte`, `start_erasing_chip`, `start_erasing_sector`, and `dump_eeprom` define the protocol; required properties include sector geometry, delays, and JEDEC-like codes. Risks: timing is polled via event-queue timestamps rather than scheduled callbacks, output-file assignment appears buggy (`output-file` stores into `input_file_name`), and many invalid sequences merely trace/reset instead of enforcing stricter hardware behavior.

## `sources/binutils-gdb/sim/ppc/hw_glue.c`
- Purpose/integration: test/utility interrupt-network device that exposes interrupt levels as MMIO registers and can apply simple boolean combination logic.
- Important symbols/risks/study notes: `hw_glue_init_address`, IO callbacks, and `hw_glue_interrupt_event` support `glue` and `glue-and` behaviors, with stubs/descriptors for other logical variants. Risk: only `glue_io` and `glue_and` are implemented; `glue->output[reg] = H2BE_4(...)` on write looks asymmetric with read-side conversion and is worth verifying for endianness expectations.

## `sources/binutils-gdb/sim/ppc/hw_htab.c`
- Purpose/integration: pseudo-devices `htab` and `pte` that prebuild a PowerPC hash page table, optionally claim physical memory, and optionally map/load binaries via BFD.
- Important symbols/risks/study notes: `htab_decode_hash_table`, `htab_map_page`, `htab_map_region`, `htab_map_binary`, and `htab_init_data_callback` are the core flow; it depends on `device_dma_*`, Open Firmware memory claiming, and BFD section iteration. Risks: code is explicitly 32-bit only, hash/PTE encoding is architecture-sensitive, binary loading ignores ELF LMAs in some cases, and overlap handling for text/data segments is heuristic.

## `sources/binutils-gdb/sim/ppc/hw_ide.c`
- Purpose/integration: simplified IDE controller model with two controllers, child disk attachment, MMIO register decoding, FIFO-based sector transfer, interrupt outputs, and optional ready-delay scheduling.
- Important symbols/risks/study notes: `ide_controller`, `decode_address`, `build_address_decoder`, `setup_fifo`, `do_command`, `do_fifo_read`, `do_fifo_write`, and `hw_ide_attach_address` drive behavior; child disk geometry may be overridden by `ide-byte-count`, `ide-sector-count`, and `ide-head-count`. Risks: command set is tiny, DMA registers are mostly inert, state machine is strict and error-prone, and CHS/LBA translation correctness depends on child geometry properties.

## `sources/binutils-gdb/sim/ppc/hw_init.c`
- Purpose/integration: pseudo-devices for simulator initialization: raw file DMA (`file`), literal data injection (`data`), binary loading/mapping (`load-binary`/`map-binary`), and stack/bootstrap setup (`stack`).
- Important symbols/risks/study notes: `dma_file`, `hw_data_init_data_callback`, `update_for_binary_section`, `hw_binary_init_data_callback`, `create_ppc_elf_stack_frame`, `create_ppc_chirp_bootargs`, and `hw_stack_ioctl`; it depends on BFD, device instances, and psim register/memory APIs. Risks: several paths assume single-cell address/size models, `ppc-xcoff` stack creation is unfinished, shared libraries are rejected, and `data` currently only supports integer properties.

## `sources/binutils-gdb/sim/ppc/hw_iobus.c`
- Purpose/integration: minimal bus shim that forwards child programmed-I/O attachments into the parent address space after range translation.
- Important symbols/risks/study notes: `hw_iobus_attach_address_callback` is effectively the whole implementation; it validates `space == 0`, translates the bus base from the unit address, and re-attaches upstream. Study this as the simplest example of the device attach contract.

## `sources/binutils-gdb/sim/ppc/hw_memory.c`
- Purpose/integration: physical memory descriptor plus allocator implementing Open Firmware-style `claim` and `release` methods over configured memory banks.
- Important symbols/risks/study notes: `hw_memory_init_address` builds the attach map and free-list, `hw_memory_set_available` syncs the `available` property, and instance methods `hw_memory_instance_claim`/`release` manage chunk splitting/merging. Risks: implementation assumes single-cell addresses/sizes, allocation is first-fit with ad hoc alignment normalization, and property/state consistency is critical because other pseudo-devices claim from this allocator.

## `sources/binutils-gdb/sim/ppc/hw_nvram.c`
- Purpose/integration: small non-volatile byte store whose top 8 bytes emulate a simple RTC, exposed through MMIO.
- Important symbols/risks/study notes: `hw_nvram_init_address` sizes/allocates storage, `hw_nvram_update_clock` mirrors host UTC plus optional `timezone` into BCD fields, and IO callbacks wrap addresses modulo device size. Risks: `hw_nvram_set_clock` is unimplemented, control-bit semantics are partial, and clock updates happen lazily on access rather than via scheduled timekeeping.
