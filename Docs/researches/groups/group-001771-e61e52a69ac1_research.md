## `sources/bpf-next/drivers/gpu/drm/radeon/atom.c`

Purpose: this is the Radeon ATOM BIOS interpreter and runtime glue. It parses an ATOM ROM image into an `atom_context`, indexes indirect-I/O microprograms, executes ATOM command tables as a bytecode VM, exposes table/header helpers, performs ASIC init via BIOS tables, and allocates scratch framebuffer-backed firmware workspace.

Important symbols and configuration:
- `atom_exec_context`: per-execution VM state, including parameter space (`ps`), workspace (`ws`), code start, loop-detection fields, and abort flag.
- Source/destination decoding tables: `atom_arg_mask`, `atom_arg_shift`, `atom_dst_to_src`, `atom_def_dst` implement ATOM operand slicing/packing for dword/word/byte subfields.
- Debug support: `atom_debug`, `DEBUG`, `SDEBUG`, `debug_depth` produce nested opcode traces when enabled.
- `atom_iio_execute()`: interprets the smaller indirect-I/O instruction stream used when `ctx->io_mode` selects `ATOM_IO_IIO | port`.
- Operand helpers: `atom_get_src_int()`, `atom_skip_src_int()`, `atom_get_dst()`, `atom_put_dst()` are the core ABI-sensitive marshaling layer between bytecode operands and hardware/register/scratch/parameter storage.
- Opcode handlers: `atom_op_*` implement arithmetic, bitwise ops, control flow, delays, data-block switching, register window switching, table calls, and a few unimplemented ops (`repeat`, `savereg`, `restorereg`, `debug`).
- `opcode_table[ATOM_OP_CNT]`: dispatch table binding opcode numbers to handler plus destination class/condition argument.
- Execution entrypoints: `atom_execute_table_locked()`, `atom_execute_table_scratch_unlocked()`, `atom_execute_table()` layer VM execution under `mutex` and `scratch_mutex`.
- Parse/init helpers: `atom_index_iio()`, `atom_parse()`, `atom_asic_init()`, `atom_parse_data_header()`, `atom_parse_cmd_header()`, `atom_allocate_fb_scratch()`.

Dependencies:
- Linux kernel services: `mutex`, `kcalloc/kzalloc/kfree`, `jiffies`, `udelay/mdelay/msleep`, `get_unaligned_le32`, endian helpers, `printk`/`pr_info`.
- DRM helpers and logging: `drm_can_sleep()`, `DRM_ERROR`, `DRM_DEBUG`.
- Radeon integration: `struct radeon_device`, `CHIP_RV515`, `CHIP_R600`, and the `card_info` callback vtable for MMIO, PLL, MC, and indirect register access.
- ATOM-specific metadata from included headers: opcode names, table names, register/table layout macros, BIOS structures like `_ATOM_VRAM_USAGE_BY_FIRMWARE`.

Integration role:
- Sits between raw BIOS tables and the Radeon driver’s hardware access hooks.
- Executes BIOS-authored command tables for init and likely later clock/power/display operations via `atom_execute_table()`.
- Uses `card_info` callbacks as the hardware abstraction boundary, so the interpreter is generic while register semantics stay in the driver.

Risks and edge cases visible here:
- Unimplemented opcodes print and continue only where reachable; BIOSes depending on `repeat/savereg/restorereg/debug` would misbehave.
- `atom_execute_table_locked()` allocates workspace with `kcalloc(4, ws, GFP_KERNEL)` but does not check for allocation failure before execution; `ws_size` is still set, so later `ctx->ws[idx]` dereferences can fault if `ws != 0` and allocation failed.
- Loop protection only detects repeated jumps to the same target over >5 seconds; more complex livelocks may evade it.
- Several I/O modes are stubbed: PCI and SYSIO register paths are not implemented.
- Bounds checks are mixed: PS/WS/FB accesses log errors, but command/data table pointer trust is mostly based on BIOS contents.
- `atom_put_dst()` special-cases register index `0` by shifting `val << 2`; this is hardware/ABI-sensitive and worth understanding before modifying.
- `atom_parse_data_header()` / `atom_parse_cmd_header()` cast BIOS memory to `u16 *` and probe `mdt[index]`/`mct[index]`; correctness depends on BIOS layout and host tolerance for potentially unaligned access.

Study notes:
- Read this as a compact bytecode VM: parse opcode, decode packed operand attributes, fetch source, optionally fetch/merge destination slice, then commit through callback-backed hardware access.
- Track the mutable global execution state in `atom_context`: `data_block`, `reg_block`, `fb_base`, `io_mode`, `divmul`, comparison flags, and `shift` are the interpreter’s implicit registers.
- `ps` is caller-provided parameter space, `ws` is per-invocation scratch workspace, and `scratch` is longer-lived firmware framebuffer scratch allocated by `atom_allocate_fb_scratch()`.
- Control-flow semantics depend on `atom_op_compare()`, `atom_op_test()`, `atom_op_jump()`, and `atom_op_switch()`, so these are the key places to study if debugging table execution.

## `sources/bpf-next/drivers/gpu/drm/radeon/atom.h`

Purpose: this header defines the public ATOM BIOS interpreter interface, ROM/table layout constants, opcode/operand encodings, I/O mode constants, and the core driver/interpreter data structures shared with Radeon code.

Important symbols and configuration:
- ROM identity/layout macros: `ATOM_BIOS_MAGIC`, `ATOM_ATI_MAGIC_PTR`, `ATOM_ROM_TABLE_PTR`, `ATOM_ROM_CMD_PTR`, `ATOM_ROM_DATA_PTR`, plus firmware-info offsets like `ATOM_FWI_DEFSCLK_PTR`.
- Command/data table constants: `ATOM_CMD_INIT`, `ATOM_CMD_SETSCLK`, `ATOM_CMD_SETMCLK`, `ATOM_CMD_SETPCLK`, `ATOM_CMD_SPDFANCNTL`, and layout fields `ATOM_CT_*`.
- VM encoding constants: `ATOM_OP_CNT`, `ATOM_OP_EOT`, `ATOM_CASE_MAGIC`, `ATOM_CASE_END`, operand classes `ATOM_ARG_*`, source alignments `ATOM_SRC_*`, workspace pseudo-registers `ATOM_WS_*`, indirect-I/O opcodes `ATOM_IIO_*`, and I/O modes `ATOM_IO_*`.
- `struct card_info`: hardware callback interface the interpreter uses for register, indirect register, memory-controller, and PLL reads/writes.
- `struct atom_context`: persistent interpreter state, including BIOS base, command/data table offsets, indexed IIO table, execution flags/registers, mutexes, and allocated scratch memory.
- Exported API: `atom_parse`, `atom_execute_table`, `atom_execute_table_scratch_unlocked`, `atom_asic_init`, `atom_destroy`, header parsers, scratch allocator, and Radeon ATOM I2C helpers.

Dependencies:
- Kernel types and locking from `<linux/types.h>` and `<linux/mutex.h>`.
- `struct drm_device` in `card_info`.
- ABI/type definitions pulled in by `"atom-types.h"`, `"atombios.h"`, and `"ObjectID.h"`.

Integration role:
- This is the contract between the generic ATOM interpreter and Radeon driver code.
- Driver code populates `card_info` callbacks and passes a BIOS blob into `atom_parse()`, then uses the exported execution/header APIs to drive BIOS-defined sequences.

Risks and study notes:
- Many constants are wire-format ABI definitions; changing values would break BIOS decoding.
- `atom_context` mixes persistent parse state with mutable execution state, so callers must respect locking and state-reset behavior in the implementation.
- The I2C helper declarations indicate ATOM is also used outside pure command-table execution, but their implementation is not visible here.
- For study, map these constants directly against the decode paths in `atom.c`; the header is mostly the authoritative schema for the VM and BIOS table layout.
