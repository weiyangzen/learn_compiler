# Research: sources/bpf-next/drivers/scsi/sd.c

Source group: `group-003277-a8fac4fe922f`
Grouped report: `Docs/researches/groups/group-003277-a8fac4fe922f_research.md`

## `sources/bpf-next/drivers/scsi/sd.c`
Purpose: primary SCSI disk block driver. It probes SCSI disk-like devices, builds/tears down `gendisk`, translates block requests into SCSI CDBs, revalidates media/capacity/features, exposes sysfs knobs, handles power management, persistent reservations, integrity/provisioning/zoned support, and completion/error policy.

Important symbols/configuration:
- Driver/module identity: `sd_template` (`struct scsi_driver`), `sd_fops`, `sd_disk_class`, block major registration via `sd_major()`.
- Request setup path:
  - `sd_init_command()` dispatches by `req_op`.
  - `sd_setup_read_write_cmnd()` is the main data-path encoder; chooses READ/WRITE 6/10/16/32 or `WRITE_ATOMIC_16`.
  - Special commands: `sd_setup_unmap_cmnd()`, `sd_setup_write_same10/16_cmnd()`, `sd_setup_write_zeroes_cmnd()`, `sd_setup_flush_cmnd()`.
  - `sd_uninit_command()` frees special payload pages from mempools.
- Queue/config helpers:
  - `sd_config_discard()`, `sd_config_write_same()`, `sd_config_atomic()`, `sd_set_flush_flag()`.
  - `sd_disable_discard()` / `sd_disable_write_same()` dynamically degrade features after command failures.
- Revalidation path:
  - `sd_revalidate_disk()` orchestrates spinup, capacity reads, VPD/mode page parsing, queue limit updates, and zoned revalidation.
  - Supporting readers: `sd_read_capacity()`, `sd_read_write_protect_flag()`, `sd_read_cache_type()`, `sd_read_block_limits()`, `sd_read_block_characteristics()`, `sd_read_block_provisioning()`, `sd_read_write_same()`, `sd_read_security()`, `sd_read_cpr()`, `sd_read_io_hints()`, `sd_read_app_tag_own()`.
- Completion/error path:
  - `sd_done()` interprets sense, adjusts completed bytes, disables unsupported provisioning ops on `ILLEGAL_REQUEST`, and delegates zoned completion.
  - `sd_eh_reset()` / `sd_eh_action()` track repeated medium-access timeouts and can offline a disk.
- Admin/sysfs:
  - Cache, start/stop policy, protection, provisioning, zeroing mode, retries, write-same limits, zoned capability, etc.
- Persistent reservations:
  - `sd_pr_*` helpers wrap `PERSISTENT_RESERVE_{IN,OUT}` and translate SCSI results to block PR status.

Dependencies:
- SCSI core command execution and mode/VPD helpers (`scsi_execute_cmd`, `scsi_mode_sense`, `scsi_report_opcode`, `scsi_get_vpd_page`).
- Block layer queue limits, `gendisk`, PM runtime, discard/write-zeroes/zone APIs, PR ops.
- Optional integrations: Opal (`CONFIG_BLK_SED_OPAL`), DIF/DIX (`sd_dif.c`), zoned block support (`sd_zbc.c`).

Integration role:
- `sd_probe()` allocates `struct scsi_disk`, binds it to the SCSI device and request queue, revalidates, configures runtime PM, and publishes the block disk.
- `sd_remove()`, `sd_shutdown()`, suspend/resume methods flush cache and optionally stop/start media according to per-device policy flags.
- Exports helper logging functions `sd_print_sense_hdr()` and `sd_print_result()` used within this subsystem.

Risks:
- Very stateful feature negotiation: queue limits depend on capacity, provisioning VPD, block limits, mode pages, zoned properties, and protection mode; wrong ordering would misconfigure the queue.
- Completion path intentionally mutates device capability flags after runtime command rejection (`UNMAP`, `WRITE SAME`); feature fallback is dynamic and request-visible.
- `sd_setup_read_write_cmnd()` mixes alignment checks, last-sector quirks, integrity setup, CDL hints, atomic writes, and CDB selection; changes here are high regression risk.
- Suspend/shutdown paths rely on policy booleans (`manage_*`, `allow_restart`, `WCE`, `media_present`) and ignore some failures intentionally to not block power transitions.
- `sd_probe()` cleanup paths are nontrivial because `disk_dev`, `gendisk`, IDA index, large-page pool users, and autopm references have different lifetimes.

Study notes:
- The core control-flow spine is `sd_probe()` -> `sd_revalidate_disk()` -> request path (`sd_init_command()` / `sd_done()`).
- Revalidation first updates queue limits in a frozen transaction, then sets capacity, then may query concurrent positioning ranges and zoned metadata once capacity is visible.
- Host- and device-level quirks are pervasive: `fix_capacity`, `guess_capacity`, `no_write_same`, `broken_fua`, `skip_ms_page_*`, `read_before_ms`, `last_sector_bug`, `no_read_capacity_16`, etc.
