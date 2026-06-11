# Research: sources/bpf-next/drivers/gpu/drm/radeon/atom.c

Source group: `group-001771-e61e52a69ac1`
Grouped report: `Docs/researches/groups/group-001771-e61e52a69ac1_research.md`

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
