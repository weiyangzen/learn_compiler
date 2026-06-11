## `sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_core.c`

Partial chunk covers sequencer firmware patch/download handling, diagnostic state dumping, SEEPROM/flexport access, and target-mode helpers guarded by `AHD_TARGET_MODE`.

Purpose:
This code supports low-level Adaptec AIC79xx controller operation. It rewrites sequencer firmware addresses after conditional patch removal, downloads instructions into sequencer RAM with parity/endian handling, probes sequencer stack depth, prints controller register state for diagnostics, reads/writes SEEPROM/VPD data, arbitrates flexport board-control access, and optionally processes target-mode incoming commands.

Important symbols:
- `ahd_check_patch()` walks the compiled `patches[]` table and decides whether firmware instructions should be accepted or skipped based on `patch_func(ahd)`.
- `ahd_resolve_seqaddr()` maps original sequencer addresses to downloaded addresses after skipped patches.
- `ahd_download_instr()` loads one firmware instruction from `seqprog`, adjusts branch targets, substitutes downloaded constants when parity bit is used as a marker, computes odd parity, endian-converts, then writes to `SEQRAM`.
- `ahd_probe_stack_size()` writes/readbacks nonzero patterns through `STACK` to infer stack depth.
- `ahd_print_register()` formats bitfield register values using an `ahd_reg_parse_entry_t` table.
- `ahd_dump_card_state()` pauses hardware if needed, saves modes, emits a large register/SCB/FIFO/stack dump, restores stack contents and mode state, then unpauses if it paused the card.
- `ahd_read_seeprom()`, `ahd_write_seeprom()`, `ahd_wait_seeprom()` operate the controller SEEPROM state machine via `SEEADR`, `SEECTL`, `SEEDAT`, `SEESTAT`.
- `ahd_verify_vpd_cksum()` and `ahd_verify_cksum()` validate VPD and SEEPROM checksums.
- `ahd_write_flexport()`, `ahd_read_flexport()`, `ahd_wait_flexport()` access flexport board-control registers through `BRDCTL`/`BRDDAT`.
- Under `AHD_TARGET_MODE`, `ahd_find_tmode_devs()`, `ahd_run_tqinfifo()`, and `ahd_handle_target_cmd()` map incoming target-mode commands to CAM ATIOs.

Dependencies:
- Hardware register I/O helpers: `ahd_inb/outb`, `ahd_inw/outw`, `ahd_inl`, SCBRAM variants, `ahd_flush_device_writes()`.
- Sequencer firmware globals/types: `seqprog`, `patches`, `struct patch`, `union ins_formats`, opcode constants.
- Kernel services: `printk`, `panic`, `kmemdup`, `kfree`, `memcpy`, `offsetof`, `ARRAY_SIZE`, `min`.
- CAM/SCSI concepts and constants in target-mode code: `union ccb`, `cam_status`, `CAM_*`, `MSG_IDENTIFY_*`, `CMD_GROUP_CODE_SHIFT`, `xpt_done()`.
- Queue/list macros: `LIST_FOREACH`, `TAILQ_FOREACH`, `SLIST_*`.

Integration role:
This chunk sits close to the hardware/firmware boundary. Sequencer download logic adapts a compiled firmware image to the detected controller features and bugs. Diagnostic dumping bridges hardware register state, software SCB queues, and sequencer-visible queues. SEEPROM/flexport routines provide persistent adapter configuration and board-control plumbing. Target-mode code integrates hardware incoming-command FIFOs with CAM target-mode request delivery.

Risks:
- `ahd_download_instr()` casts `&seqprog[instrptr * 4]` to `uint32_t *`; alignment assumptions matter on strict-alignment architectures unless `seqprog` is suitably aligned.
- Patch/address resolution depends on sorted `patches[]` entries and correct `skip_instr`/`skip_patch` metadata; bad tables can corrupt branch targets.
- Several failures call `panic()`, appropriate for impossible firmware/hardware states but high blast radius.
- `ahd_probe_stack_size()` loops until mismatch; it relies on finite hardware stack behavior.
- `ahd_dump_card_state()` touches many registers and FIFO/stack state; it carefully saves/restores modes and stack, but diagnostic paths can still perturb fragile hardware if assumptions break.
- `ahd_read_seeprom()` bytestream mode advances `buf` as `uint16_t *` after writing two bytes, which is intentional but easy to misread.
- Target-mode command handling assumes `lstate` or `black_hole` is available before dereferencing; disabled-LUN paths depend on target-mode setup invariants not visible in this chunk.

Study notes:
- Read the sequencer patch table and opcode format definitions alongside `ahd_check_patch()`, `ahd_resolve_seqaddr()`, and `ahd_download_instr()`; those three form the firmware relocation pipeline.
- For diagnostics, trace mode transitions in `ahd_dump_card_state()` before interpreting register reads.
- For persistent configuration, compare `struct seeprom_config` and `struct vpd_config` layouts with checksum ranges here.
- Target-mode code has substantial disabled blocks under `#if NOT_YET`; distinguish compiled behavior from historical/planned implementation.
