# Research: sources/bpf-next/drivers/input/mouse/elan_i2c_core.c

Source group: `group-002026-5fbfe763299f`
Grouped report: `Docs/researches/groups/group-002026-5fbfe763299f_research.md`

## `sources/bpf-next/drivers/input/mouse/elan_i2c_core.c`
Purpose: Main Elan touchpad driver core handling probe, capability discovery, sysfs, firmware update orchestration, calibration/baseline acquisition, IRQ report parsing, PM suspend/resume, and input device registration.

- Important symbols/config:
  `struct elan_tp_data` is the driver state container: transport ops, regulator, firmware metadata, report capabilities, baseline cache, input devices, and quirks.
  `elan_i2c_lookup_quirks()` and `elan_get_fwinfo()` encode model/IC-specific behavior for wakeup and firmware geometry/page sizing.
  Sysfs groups expose product/fw/sample/IAP versions, checksum, mode, calibration, firmware update, and baseline capture.
- Dependencies:
  Calls through `data->ops` for all transport-specific operations.
  Uses regulator, firmware, PM wake IRQ, input MT, IRQ, completion, property, and sysfs kernel subsystems.
- Integration role:
  Chooses transport backend at probe time based on adapter capabilities, then performs common init/query/setup and registers one or two input devices (`Elan Touchpad`, optional `Elan TrackPoint`).
  Owns the firmware update sequence, including signature validation and reinitialization after update.
- Behavior highlights:
  Initialization flow is probe -> transport init -> query product/fw info -> query geometry/resolution/traces -> setup input devices -> register IRQ and inputs.
  `elan_query_device_parameters()` prefers firmware properties from ACPI/DT but falls back to device queries.
  Firmware update validates a trailing firmware signature, disables IRQs, programs pages from boot-page boundary onward, waits for reset, then verifies checksum.
  ISR demultiplexes touchpad vs trackpoint reports by report ID and supports both normal and high-precision absolute reports.
  Suspend either puts the device to sleep as a wakeup source or fully powers/regulator-disables it.
- Risks:
  Firmware update logic depends on correct `fw_validpage_count`, `fw_page_size`, and signature address derived from IC/IAP versions.
  The code uses cached metadata such as `report_len`, `pressure_adjustment`, and `report_features`; bad transport answers propagate widely.
  Resume path conditionally skips reset for quick-wakeup quirks, so devices with inaccurate quirk matching may resume unreliably.
- Study notes:
  This file is policy-heavy; most interesting transport differences are abstracted out.
  Baseline acquisition and calibration temporarily set calibration mode and disable IRQs, mirroring the firmware-update pattern of serialized device access.
