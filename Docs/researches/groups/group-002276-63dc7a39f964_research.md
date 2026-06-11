## `sources/bpf-next/drivers/memory/tegra/tegra124.c`
Purpose: SoC data file for Tegra124/Tegra132 memory controller support. It is mostly declarative: memory clients, SMMU software groups, reset lines, ICC behavior, interrupt masks, and final `tegra_mc_soc` descriptors.

Important symbols/configuration:
- `tegra124_mc_clients[]`: per-memory-client table with client ID, name, SWGROUP, SMMU enable bit, latency allowance register/field, and default LA value.
- `tegra124_swgroups[]`, `tegra124_group_drm[]`, `tegra124_groups[]`: SMMU grouping metadata, including a DRM group spanning `DC/DCB/VIC`.
- `tegra124_mc_resets[]`: reset line definitions built via `TEGRA124_MC_RESET(...)`.
- `tegra124_mc_icc_*()`: ICC translation/aggregation/set hooks. Isochronous tags are assigned to `DC/DCB/PTC/VI`; ISO peak BW gets scaled by 400%.
- `tegra124_mc_soc` and `tegra132_mc_soc`: final SoC descriptors selected by `CONFIG_ARCH_TEGRA_124_SOC` / `CONFIG_ARCH_TEGRA_132_SOC`.

Dependencies:
- `mc.h` for shared Tegra MC/SMMU structures, common reset ops, IRQ handlers, register layouts, ICC helpers.
- `dt-bindings/memory/tegra124-mc.h` for reset/software-group IDs.
- Linux ICC core and OF phandle translation APIs.

Integration role:
- Supplies platform-specific tables consumed by the common Tegra MC driver. The common code uses these tables to expose MC clients to IOMMU/ICC code, program latency allowances, and manage resets/interrupt decoding.

Risks:
- This file is table-heavy; wrong register offsets, default LA values, or SWGROUP mappings would silently misconfigure arbitration/SMMU routing.
- `tegra124_mc_icc_set()` is a stub with `TODO: program PTSA`, so ICC requests only aggregate metadata today and do not actively tune PTSA hardware here.
- `tegra124_mc_of_icc_xlate_extended()` indexes `mc->soc->clients[idx]` after finding a node with matching `node->id == idx`; that assumes ICC node IDs line up with array indexing in the surrounding common code.

Study notes:
- Read this alongside `mc.h` and common Tegra MC probe code to see how client arrays become ICC nodes.
- The client table shows the hardware split between SMMU enable bits (`regs.smmu`) and latency allowance programming (`regs.la`), which is the core abstraction reused across older Tegra parts.

## `sources/bpf-next/drivers/memory/tegra/tegra186-emc.c`
Purpose: External Memory Controller driver for Tegra186+ platforms that delegates DVFS/BW policy to BPMP firmware and exposes EMC as an interconnect provider.

Important symbols/configuration:
- `struct tegra186_emc`: driver state holding BPMP handle, EMC/DBB clocks, DVFS pairs, debugfs state, and ICC provider.
- `tegra186_emc_get_emc_dvfs_latency()`: fetches DVFS `(freq, latency)` pairs via `MRQ_EMC_DVFS_LATENCY`, initializes debugfs min/max, and constrains the EMC clock range.
- Debugfs files: `available_rates`, `min_rate`, `max_rate`.
- `tegra186_emc_interconnect_init()`: creates two ICC nodes, `TEGRA_ICC_EMC` and `TEGRA_ICC_EMEM`, and links them.
- `tegra186_emc_probe()`: gets BPMP, clocks, optional DBB clock, populates DVFS/debugfs, advertises BPMP support back to the parent MC, and initializes ICC.
- OF match table is gated by per-SoC `CONFIG_ARCH_TEGRA_*_SOC`.

Dependencies:
- BPMP RPC APIs (`soc/tegra/bpmp.h`) and MRQs `MRQ_EMC_DVFS_LATENCY` / `MRQ_BWMGR_INT`.
- Clock framework for rate-range enforcement.
- ICC provider APIs; aggregation callback is reused from the parent MC SoC descriptor.

Integration role:
- Child platform driver under the MC node. It bridges Linux EMC clock management and interconnect requests to BPMP firmware.
- The parent MC driver later uses `mc->bpmp` and `mc->bwmgr_mrq_supported` when servicing BW requests.

Risks:
- `tegra186_emc_icc_set_bw()` is intentionally a no-op; effective bandwidth control depends on the parent MC driver forwarding requests to BPMP later.
- The driver stores the BPMP reference into `mc->bpmp` from the child probe path; if probe/remove ordering changes, parent/child lifetime coupling matters.
- Debugfs rate setters only accept exact firmware-advertised frequencies.

Study notes:
- The control split is important: EMC owns the clock/debugfs/ICC provider endpoint, but BPMP decides the actual frequency.
- Compare with `tegra20-emc.c` and `tegra210-emc-core.c` to see the shift from direct register programming to firmware-managed DVFS.

## `sources/bpf-next/drivers/memory/tegra/tegra186.c`
Purpose: Tegra186 MC SoC description plus Tegra186-specific probe/resume logic for channel mapping and stream-ID override programming.

Important symbols/configuration:
- `tegra186_mc_probe()`: maps the broadcast channel and per-channel MMIO windows, handling the Tegra264-compatible DT layout where the SID region may be absent.
- `tegra186_mc_client_sid_override()`: programs SID override/security registers per client when IOMMU support is enabled.
- `tegra186_mc_probe_device()`: parses a device’s `interconnects` phandles, finds MC client IDs targeting this MC, and applies the device’s stream ID override.
- `tegra186_mc_resume()`: reapplies stored SIDs after resume.
- `tegra186_mc_ops`: hooks into common MC code for probe/remove/resume/probe_device.
- `tegra186_mc_clients[]`: large SID mapping table from memory client IDs to hardware override/security registers.
- `tegra186_mc_soc`: final SoC descriptor with 40-bit addressing, 4 channels, per-channel interrupt mask, and common IRQ handlers.

Dependencies:
- Linux IOMMU API via `tegra_dev_iommu_get_stream_id()`.
- Device-tree `interconnects` parsing.
- `dt-bindings/memory/tegra186-mc.h` for client and SID enums.
- Common MC framework in `mc.h`.

Integration role:
- Provides the Tegra186 MC implementation used by later SoCs too; `tegra194.c` reuses `tegra186_mc_ops`.
- Connects Linux device stream IDs to MC-side SID override registers, which is central for SMMU/IOMMU routing.

Risks:
- SID override writes are conditional on secure-firmware policy bits; Linux may silently be unable to override some clients if firmware locked them.
- Probe logic assumes the `interconnects` entries naming this MC carry a client ID in `args[0]`.
- DT resource naming (`sid`, `broadcast`, `ch%u`) must match expectations exactly.

Study notes:
- This file is the first point where MC and IOMMU become tightly coupled through SID override registers.
- The client table is pure hardware description; the behavioral logic is mostly in probe/resume and the common MC layer.

## `sources/bpf-next/drivers/memory/tegra/tegra194.c`
Purpose: Tegra194 SoC description for the MC, mainly a larger client/SID register map plus SoC-level interrupt/channel configuration.

Important symbols/configuration:
- `tegra194_mc_clients[]`: very large list of memory clients and their SID override/security registers, covering MIU, ISP, XUSB, SDMMC, VIC/VI, NVDEC/NVENC, PCIe, PVA/DLA, RCE, etc.
- `tegra194_mc_intmasks[]`: enables route-sanity, carveout, security, VPR, and EMEM decode error interrupts.
- `tegra194_mc_soc`: 40-bit, 16-channel MC descriptor, using `tegra186_mc_ops` and common `tegra_mc_icc_ops`.

Dependencies:
- `dt-bindings/memory/tegra194-mc.h` for client and SID identifiers.
- Shared Tegra MC code in `mc.h`.
- Reuses Tegra186 behavioral ops rather than defining its own probe/remove logic.

Integration role:
- Data-only extension of the Tegra186-style MC framework for a newer SoC with more clients and more channels.

Risks:
- Several register mappings look collision-prone and should be verified against hardware docs:
  - `APER` shares `0x3c0/0x3c4` with `NVDECSRD`.
  - `NVJPGSRD` and `NVJPGSWR` both use `0x3f0/0x3f4`.
  - `DPMUR` shares `0x598/0x59c` with `MIU4W`.
  These may be intentional aliases, but they are worth confirming.
- Because this is mostly declarative data, copy/paste mistakes are a high-value review target.

Study notes:
- Best read as a hardware register map, not algorithmic code.
- Compare the client list with Tegra186 to see the expansion to more accelerator and PCIe endpoints while retaining the same SID override mechanism.

## `sources/bpf-next/drivers/memory/tegra/tegra20-emc.c`
Purpose: Full Tegra20 External Memory Controller driver. It manages timing tables from DT, clock-change handshakes, devfreq-based scaling, debugfs controls, IRQ handling, DRAM identification, and ICC-based bandwidth requests.

Important symbols/configuration:
- Register definitions for EMC timing, debug, power-stat, MRR, calibration, and clock-change control.
- `struct emc_timing`: one EMC frequency point with a flat register image for `emc_timing_registers[]`.
- `struct tegra_emc`: main state object, including timings, rate requests from multiple subsystems, debugfs, devfreq, ICC provider, LPDDR2 identity fields, and lock.
- Timing management:
  - `tegra20_emc_load_timings_from_dt()`, `load_one_timing_from_dt()`
  - `tegra20_emc_find_timing()`
  - `emc_prepare_timing_change()` / `emc_complete_timing_change()`
  - `tegra20_emc_clk_change_notify()` clock notifier.
- Rate arbitration:
  - `requested_rate[EMC_RATE_*]` tracks devfreq/debugfs/ICC constraints.
  - `emc_request_rate()` resolves a global min/max envelope and applies it through OPP.
- Runtime control:
  - debugfs `available_rates`, `min_rate`, `max_rate`
  - devfreq simple-ondemand integration
  - ICC provider: `emc_icc_set()` converts BW to minimum EMC clock based on DRAM bus width.
- DRAM discovery:
  - LPDDR2 mode register reads (`emc_read_lpddr_mode_register()`)
  - RAM-code and optional LPDDR2-info matching in DT (`tegra20_emc_find_node_by_ram_code()`).

Dependencies:
- Clock, OPP, devfreq, debugfs, IRQ, ICC, DT APIs.
- `soc/tegra/common.h`, `soc/tegra/fuse.h`, `jedec_ddr.h`, `of_memory.h`.
- Requires DT-provided timing tables compatible with `"nvidia,tegra20-emc-table"`.

Integration role:
- Directly controls EMC hardware on Tegra20, unlike later BPMP-backed designs.
- Serves as both a clock/DVFS consumer and an ICC provider to translate bandwidth requests into clock rates.

Risks:
- Probe ignores failures from `tegra20_emc_interconnect_init()` and `tegra20_emc_devfreq_init()` because their return values are not checked; the driver can succeed with partial functionality.
- Timing correctness depends entirely on DT table contents and exact register ordering in `emc_timing_registers[]`.
- The MRR-based LPDDR2 identification path can disable timing selection if reads fail (`mrr_error`), falling back to no timing table.

Study notes:
- This is the clearest “software owns EMC DVFS” implementation in the subset.
- The multi-source rate constraint model (`DEVFREQ`, `DEBUG`, `ICC`) is a useful pattern reused conceptually in later drivers, though later SoCs offload the actual decision.

## `sources/bpf-next/drivers/memory/tegra/tegra20.c`
Purpose: Tegra20 MC SoC description plus Tegra20-specific reset control, interrupt decoding, ICC tagging/aggregation, and a debugfs-backed statistics sampler.

Important symbols/configuration:
- `tegra20_mc_clients[]`: client ID/name table for older Tegra20 MC.
- `tegra20_mc_resets[]` and `tegra20_mc_reset_ops`: hot-reset, DMA block/unblock, idle-status, and reset-status support using Tegra20-specific register layout.
- `tegra20_mc_icc_*()`: ICC set/aggregate/translate hooks. ISO clients are inferred by client name prefix (`display*`, `vi*`); ISO peak BW is scaled by 300%.
- Statistics subsystem:
  - `struct tegra20_mc_stat_gather`, `struct tegra20_mc_client_stat`
  - `tegra20_mc_stat_gather()`, `tegra20_mc_collect_stats()`
  - `tegra20_mc_stats_show()` creates a `stats` debugfs seqfile with per-client utilization/arbitration metrics.
- `tegra20_mc_handle_irq()`: decodes EMEM decode, GART, and security violations into human-readable logs using client IDs and status registers.
- `tegra20_mc_soc`: final SoC descriptor.

Dependencies:
- `dt-bindings/memory/tegra20-mc.h`
- Common MC helpers and error-name tables from `mc.h`
- Debugfs seqfile helpers and shared IRQ framework.

Integration role:
- Supplies the oldest MC backend in this subset, including unique per-client stats gathering that later SoCs do not expose here.
- Its ICC ops are referenced by the Tegra20 EMC driver for bandwidth aggregation rules.

Risks:
- Stats collection is serialized by a global mutex and sleeps for `MC_STAT_SAMPLE_TIME_USEC`; frequent reads can be intrusive.
- IRQ decoding indexes `mc->soc->clients[id]` directly from status bits, so correctness depends on the hardware ID space matching the table.
- Name-prefix-based ISO tagging is simple but fragile if client naming changes.

Study notes:
- This file shows the older Tegra MC model before SID override and firmware-assisted bandwidth management.
- The stats code is notable because it turns obscure arbitration counters into per-client percentages for debugfs.

## `sources/bpf-next/drivers/memory/tegra/tegra210-emc-cc-r21021.c`
Purpose: Concrete Tegra210 EMC clock-change/training sequence implementation for table revision `0x7` (`DVFS_CLOCK_CHANGE_VERSION 21021`).

Important symbols/configuration:
- `tegra210_emc_r21021`: exported sequence object with `.set_clock` and `.periodic_compensation`.
- Periodic compensation path:
  - moving-average helpers/macros over `ptfv_list[]`
  - `tegra210_emc_get_clktree_delay()`
  - `periodic_compensation_handler()`
  - `tegra210_emc_r21021_periodic_compensation()`
- Main DVFS sequence:
  - `tegra210_emc_r21021_set_clock()`
  - extremely stateful, hardware-specific sequence covering DLL disable/prelock, autocal staging, LPDDR4/LPDDR3/DDR3-specific MRW/ZQCAL flows, shadow register programming, MC LA/updown programming, power ramp down/up, clock trigger, and post-change restore.
- Verbosity flags (`INFO`, `STEPS`, `REG_LISTS`, etc.) are compiled in but currently all route through `dev_dbg()` with no runtime flag gating.

Dependencies:
- `tegra210-emc.h` and `tegra210-mc.h` for register indexes, timing structure layout, helper prototypes, and DRAM-type constants.
- Shared helpers from `tegra210-emc-core.c`: `tegra210_emc_timing_update()`, `tegra210_emc_dll_disable()`, `tegra210_emc_do_clock_change()`, `tegra210_emc_compensate()`, `ccfifo_writel()`, etc.

Integration role:
- This is the hardware choreography engine used by the Tegra210 EMC core once a timing table revision matches `0x7`.
- It translates a timing-table entry into the precise register writes and waits required for safe DRAM frequency switching.

Risks:
- Very high complexity and heavy dependence on opaque timing-table fields; small mistakes can break DRAM stability.
- Many constants are “policy in code” rather than data-driven, especially LPDDR4 WAR/ZQCAL logic.
- Uses static local state `fsp_for_next_freq`, so sequence behavior depends on prior transitions.

Study notes:
- Treat this as microcode expressed in C.
- Best approach is to study it in phases: periodic compensation, prelock, shadow programming, clock trigger, and post-switch restore. Reading it together with the core helper file is necessary.

## `sources/bpf-next/drivers/memory/tegra/tegra210-emc-core.c`
Purpose: Core Tegra210 EMC driver. It loads reserved-memory timing tables, picks a revision-specific sequence, attaches to the Tegra EMC clock provider, manages refresh derating/training, exposes debugfs, and handles suspend/resume.

Important symbols/configuration:
- `tegra210_emc_sequences[]`: currently only `tegra210_emc_r21021`.
- `tegra210_emc_table_register_offsets`: massive register-index map describing how timing-table arrays map to real EMC/MC registers, including burst, trim, per-channel, MC, and LA-scale regions.
- Periodic operations:
  - `tegra210_emc_train()` / start/stop timer
  - `tegra210_emc_poll_refresh()` / start/stop timer
  - thermal cooling-device ops toggle refresh polling.
- Core helpers:
  - `tegra210_emc_set_refresh()`
  - `tegra210_emc_mrr_read()`
  - `tegra210_emc_do_clock_change()`
  - `tegra210_emc_find_timing()`
  - `tegra210_emc_wait_for_update()`
  - DLL helpers, compensation helpers, power-ramp helpers, timing adjustment.
- Clock provider integration:
  - `tegra210_emc_set_rate()` is the callback used by `tegra210_clk_emc_attach()`.
  - `provider.configs[]` is populated from the timing table and `MC_EMEM_ARB_MISC0_EMC_SAME_FREQ`.
- Debugfs files: `available_rates`, `min_rate`, `max_rate`, `temperature`.
- Probe flow:
  - map EMC + channel windows
  - detect DRAM type/device/channel count
  - attach reserved-memory `nominal` and optional `derated` tables
  - validate timings, select current rate, choose sequence by table revision
  - attach to EMC clock and register thermal cooling device.

Dependencies:
- Tegra clock framework (`tegra210_clk_emc_attach/detach/update_setting`, EMC DLL controls).
- Reserved memory loader populated by `tegra210-emc-table.c`.
- Thermal framework, debugfs, DT, MC accessors.
- `tegra210-emc.h` / `tegra210-mc.h`.

Integration role:
- Central orchestrator for Tegra210 EMC. The sequence file supplies hardware steps; this core file supplies table management, runtime policy, timers, and external interfaces.

Risks:
- Probe requires the live EMC clock rate to match an entry in the reserved-memory table exactly.
- `tegra210_emc_validate_timings()` only performs monotonicity/basic checks; malformed tables could still pass.
- Refresh polling and training both act on live DRAM state via timers; race control relies on `emc->lock`.
- Remove path detaches the clock and releases reserved memory, but the module otherwise assumes this subsystem remains resident and stable.

Study notes:
- The key abstraction is “reserved-memory timing tables + revision-specific sequence”.
- The register-offset table is ABI-like: table layout in memory must stay in lockstep with these indexes.

## `sources/bpf-next/drivers/memory/tegra/tegra210-emc-table.c`
Purpose: Reserved-memory loader for Tegra210 EMC timing tables.

Important symbols/configuration:
- `TEGRA_EMC_MAX_FREQS` limits scanning to 16 timing entries.
- `tegra210_emc_table_device_init()`: maps a reserved-memory region, counts entries until `revision == 0`, and assigns the first table as `nominal` and the second as `derated`.
- `tegra210_emc_table_device_release()`: unmaps the table.
- `tegra210_emc_table_ops` and `RESERVEDMEM_OF_DECLARE(...)`: binds the loader to reserved-memory nodes compatible with `"nvidia,tegra210-emc-table"`.

Dependencies:
- Linux reserved-memory framework.
- `struct tegra210_emc` and `struct tegra210_emc_timing` from `tegra210-emc.h`.

Integration role:
- Supplies the raw timing-table blobs consumed by `tegra210-emc-core.c`. Without this hook, the core driver would have no frequency table or revision metadata.

Risks:
- Assumes the table is a flat array of `struct tegra210_emc_timing` in reserved memory and uses `revision == 0` as the terminator.
- Only two tables are supported semantically; extra tables log a warning and are ignored.
- If derated and nominal entry counts differ, initialization fails.

Study notes:
- This file defines the data-loading contract for Tegra210 EMC timing blobs.
- It is small but critical because the rest of the Tegra210 EMC stack trusts the mapped table contents almost completely.
