# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/lio_ethtool.c

Source group: `group-002424-ff01da74e230`
Grouped report: `Docs/researches/groups/group-002424-ff01da74e230_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/lio_ethtool.c`

- Purpose: ethtool control surface for LiquidIO PF/VF devices. This file exposes link settings, channels/ring counts, pause/coalesce/FEC controls, EEPROM text, register dumps, stats strings, stats collection, and physical-ID LED handling.
- Important symbols:
  - `lio_get_link_ksettings()` / `lio_set_link_ksettings()`: translate firmware/link-state fields into ethtool capabilities, including special 10G/25G and FEC handling for CN2350/CN2360 subsystems.
  - `lio_ethtool_get_channels()` / `lio_ethtool_set_channels()`: query and reconfigure combined queue counts, delegating heavy reset work to `lio_reset_queues()`.
  - `lio_ethtool_get_ringparam()` / `lio_ethtool_set_ringparam()`: expose and change descriptor counts, again via full queue reset/rebuild.
  - `lio_reset_queues()`: central ethtool-triggered reconfiguration path that drains requests, disables queues/interrupts/NAPI, rebuilds IQ/OQ state, recreates gather lists/workqueues, and optionally informs firmware of new queue counts.
  - `lio_get_ethtool_stats()` / `lio_vf_get_ethtool_stats()`: flatten firmware stats, queue stats, and host stats into ethtool’s string-indexed arrays.
  - `octnet_get_intrmod_cfg()` / `octnet_set_intrmod_cfg()` and `lio_get_intr_coalesce()` / `lio_set_intr_coalesce()`: adaptive and fixed interrupt moderation control through soft commands and direct CSR programming.
  - `lio_get_regs()` with `cn23xx_read_csr_reg()`, `cn23xx_vf_read_csr_reg()`, `cn6xxx_read_csr_reg()`, `cn6xxx_read_config_reg()`: debugging register dumps keyed by chip family.
  - `lio_get_fecparam()` / `lio_set_fecparam()`: ethtool FEC wrapper over core-layer `liquidio_get_fec()` / `liquidio_set_fec()`.
- Dependencies/configuration:
  - Depends on the core-layer control helpers from `lio_core.c` (`liquidio_set_feature`, `liquidio_get_speed`, `liquidio_get_fec`, `liquidio_setup_io_queues`, `lio_setup_glists`, `setup_rx_oom_poll_fn`, `cleanup_rx_oom_poll_fn`, `lio_wait_for_clean_oq`).
  - Uses chip-specific register definitions from `cn66xx_regs.h`, `cn23xx_pf_device.h`, and `cn23xx_vf_device.h`.
  - Stats string tables (`oct_stats_strings`, `oct_vf_stats_strings`, `oct_iq_stats_strings`, `oct_droq_stats_strings`) define the ABI/order of ethtool stats output.
- Integration role:
  - This is the operational management layer above the datapath: userspace ethtool requests land here, then become soft commands, CSR writes, or full queue resets.
  - `liquidio_set_ethtool_ops()` installs PF vs VF operation tables, so this file is the public management API surface for each netdev.
- Risks and study notes:
  - Firmware version gating uses plain `strcmp()` against strings like `"1.6.1"` and `"1.7.1"`, which is lexicographic rather than semantic version comparison.
  - `lio_ethtool_set_channels()` and `lio_ethtool_set_ringparam()` set `LIO_IFSTATE_RESETTING` and may stop the netdev before calling `lio_reset_queues()`, but on some error exits they do not visibly clear the resetting bit or reopen the interface.
  - `cn23xx_read_csr_reg()` has suspicious nested/reused `for (i ...)` loops in the register-dump code; output ordering and coverage look fragile.
  - `lio_reset_queues()` mixes queue-count changes and descriptor-count changes in one long teardown/rebuild path; understanding error handling requires reading it alongside `liquidio_setup_io_queues()` and interrupt reallocation in `lio_core.c`.
