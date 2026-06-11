## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/tonga_baco.h`
- **Purpose:** Tiny interface header for Tonga BACO support; it only exposes the ASIC-specific BACO state transition entrypoint.
- **Important symbols/configuration:** Includes `smu7_baco.h`, so `struct pp_hwmgr` and `enum BACO_STATE` come from the SMU7 BACO layer. Declares `tonga_baco_set_state(struct pp_hwmgr *hwmgr, enum BACO_STATE state)`.
- **Dependencies:** Hard-coupled to the SMU7/Tonga BACO implementation model rather than generic PM code.
- **Integration role:** Lets the Tonga hwmgr bind a `set_asic_baco_state` callback without exposing implementation details in the caller.
- **Risks:** None in-file beyond ABI coupling to `smu7_baco.h`; any enum or prototype drift would break callers at compile time.
- **Study notes:** This header mirrors the Vega10 BACO header shape, suggesting a per-ASIC BACO shim pattern in `hwmgr`.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_baco.c`
- **Purpose:** Implements Vega10 BACO enter/exit sequencing by programming register script tables and coordinating with the SMU.
- **Important symbols/configuration:** `pre_baco_tbl`, `enter_baco_tbl`, `exit_baco_tbl`, and `clean_baco_tbl` are static command arrays of `soc15_baco_cmd_entry`. They encode ordered register operations such as `CMD_READMODIFYWRITE`, `CMD_WAITFOR`, `CMD_WRITE`, and `CMD_DELAY_MS` against `NBIF` and `THM` registers like `mmBACO_CNTL`, `mmTHM_BACO_CNTL`, and BIOS scratch registers.
- **Dependencies:** Uses SOC15 register macros (`SOC15_REG_ENTRY`), SMU messaging (`smum_send_msg_to_smc`, `PPSMC_MSG_EnterBaco`), BACO helpers (`smu9_baco_get_state`, `soc15_baco_program_registers`), and kernel sleep (`msleep`).
- **Integration role:** `vega10_baco_set_state` is the hwmgr-facing callback later installed by `vega10_hwmgr.c`; it is the ASIC-specific implementation behind powerplay BACO transitions.
- **Risks:** Return-value logic is non-obvious: success is implied when helper calls return nonzero in several branches, and the function falls back to `-EINVAL` otherwise. That makes the helper contract critical. Sequence timing is also hardware-sensitive, especially the explicit `msleep(20)` and table delays.
- **Study notes:** Read this together with the generic SOC15 BACO executor to understand the command-table semantics; the core logic here is mostly declarative sequencing rather than policy.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_baco.h`
- **Purpose:** Public declaration point for Vega10 BACO state control.
- **Important symbols/configuration:** Includes `smu9_baco.h` and declares `vega10_baco_set_state(struct pp_hwmgr *hwmgr, enum BACO_STATE state)`.
- **Dependencies:** Bound to the SMU9 BACO type definitions and the Vega10 BACO implementation.
- **Integration role:** Consumed by `vega10_hwmgr.c` to wire `.set_asic_baco_state = vega10_baco_set_state`.
- **Risks:** Minimal; it is a strict interface header.
- **Study notes:** The only difference from `tonga_baco.h` is the SMU generation include, reinforcing that BACO APIs are intentionally stable across ASIC families while backend wiring differs.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_hwmgr.c`
- **Purpose:** Main Vega10 power-management backend. It initializes backend state, derives DPM/voltage tables from the PPT/ATOM firmware, populates SMU tables, enables runtime features, manages power states, exposes sensors/sysfs-style data, and binds the `pp_hwmgr_func` vtable.
- **Important symbols/configuration:** `channel_number[]` maps DRAM interleave encoding to channel counts; `CLOCK_ID_e` is used for clock queries; `PhwVega10_Magic` guards `struct vega10_power_state` casts. The file defines the full `vega10_hwmgr_funcs` dispatch table and installs BACO hooks via `.get_asic_baco_state = smu9_baco_get_state` and `.set_asic_baco_state = vega10_baco_set_state`.
- **Important control flow:** Backend bring-up is `vega10_hwmgr_backend_init` -> `vega10_enable_dpm_tasks` -> `vega10_init_smc_table` -> feature enables. SMU PP table population fans out through helpers like `vega10_populate_all_graphic_levels`, `vega10_populate_all_memory_levels`, `vega10_populate_smc_uvd_levels`, `vega10_populate_avfs_parameters`, and `vega10_populate_gpio_parameters`.
- **DPM/voltage handling:** The file constructs software DPM tables from PPT dependency tables, trims them to firmware limits, uploads soft min/max indices, and updates them again on state changes. Overdrive/ODN support is handled by `vega10_odn_*` helpers, which patch clock-voltage dependency tables and may disable AVFS when VDDC is customized.
- **Dependencies:** Very broad coupling to AMDGPU/powerplay internals: `hwmgr.h`, ATOM firmware helpers, SMU9 messaging, Vega10 PPT structures, SOC15 register access, thermal/fan/power containment code, PCIe helpers, and various firmware-defined structs like `PPTable_t`, `Watermarks_t`, `AvfsTable_t`, and feature/message enums.
- **Integration role:** This is the central Vega10 PM backend implementation. Other code talks to it almost entirely through the `pp_hwmgr_func` vtable. It also bridges VBIOS/PPT data into firmware-consumable SMU tables and maps OS/display/overdrive requests into SMU messages.
- **Risks:** This code is highly stateful and hardware-contract-heavy. Many helpers assume valid PPT counts, matching dependency-table ordering, and fixed SMU table capacities. Several routines mutate both live DPM tables and “golden” copies, so OD restore/update flows are easy to get wrong. Feature enablement depends on several flags (`not_vf`, `pp_one_vf`, registry bits, platform caps, SMU version), making behavior matrix-heavy. Sensor and sysfs output paths assume SMC messages succeed and that returned indices remain within table bounds.
- **Study notes:** Best reading path is: backend init, feature-cap setup, DPM-table construction, SMU-table upload, power-state transition path, then sensor/sysfs helpers. Keep the header open while reading; many fields referenced here live in `struct vega10_hwmgr` and `struct vega10_smc_state_table`.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_hwmgr.h`
- **Purpose:** Declares the Vega10 PM backend’s data model: feature indices, power-state structs, DPM tables, registry/config state, ODN tables, SMU table wrappers, and public entrypoints.
- **Important symbols/configuration:** `GNLD_*` enumerates SMU feature slots and defines `GNLD_DPM_MAX`/`GNLD_FEATURES_MAX`; `SMC_DPM_FEATURES` is the bitmap used to start/stop core DPM features. Key runtime structs are `vega10_power_state`, `vega10_single_dpm_table`, `vega10_dpm_table`, `vega10_registry_data`, `vega10_odn_dpm_table`, `vega10_smc_state_table`, and the top-level `vega10_hwmgr`.
- **Capacity/layout constraints:** `VEGA10_MAX_HARDWARE_POWERLEVELS`, `MAX_REGULAR_DPM_NUMBER`, `MAX_PCIE_CONF`, and `VEGA10_MAX_LEAKAGE_COUNT` set many static array sizes that the `.c` code relies on when trimming and filling tables.
- **Dependencies:** Pulls in `hwmgr.h`, `smu9_driver_if.h`, `ppatomctrl.h`, `ppatomfwctrl.h`, `vega10_ppsmc.h`, and `vega10_powertune.h`, so it sits at the intersection of generic powerplay, firmware control, and SMU table definitions.
- **Integration role:** Acts as the shared contract between `vega10_hwmgr.c` and related helpers/modules. The function prototypes expose only a few entrypoints externally; most of the value is in shared struct definitions.
- **Risks:** Feature enum order is effectively ABI for sysfs reporting and bitmask operations. Static array sizing means count validation in callers is essential; many code paths assume table counts fit `MAX_REGULAR_DPM_NUMBER`. The registry/config struct is large and sparse, so uninitialized or stale fields can subtly alter capability decisions.
- **Study notes:** This header explains most “magic numbers” and field accesses in `vega10_hwmgr.c`; it is the right place to decode state ownership and which tables are firmware-facing versus software-only.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`
- **Purpose:** Aggregates Vega10 ASIC register headers needed by PM code.
- **Important symbols/configuration:** Includes default, offset, and mask headers for `THM`, `MP`, `GC`, and `NBIO` blocks: `thm_9_0_*`, `mp_9_0_*`, `gc_9_0_*`, and `nbio_6_1_*`.
- **Dependencies:** Purely compile-time; consumers expect generated register definitions to exist under `asic_reg/...`.
- **Integration role:** Simplifies source files like `vega10_baco.c` and `vega10_hwmgr.c` by providing a single include for the relevant register namespaces.
- **Risks:** Version skew is the main concern: wrong block revision headers would silently misdefine offsets/masks and break hardware programming.
- **Study notes:** This file is a register-definition umbrella, not logic. When a source references `mm...` or `...__MASK` macros, this include chain is typically where they originate.
