# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu9_driver_if.h

Source group: `group-001594-04e97ddb1075`
Grouped report: `Docs/researches/groups/group-001594-04e97ddb1075_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu9_driver_if.h`
Purpose: ABI header for the SMU9 driver/firmware interface. It defines the packed PowerPlay table (`PPTable_t`), watermark/AVFS tables, table IDs, and bitfields/messages the host driver uses when exchanging structured data with SMU firmware.

Important symbols/configuration:
- `SMU9_DRIVER_IF_VERSION 0xE` is the compatibility gate; the file explicitly requires version bumps on any struct layout change.
- DPM sizing macros (`NUM_*_DPM_LEVELS`) shape all fixed arrays and therefore the wire layout.
- `PPTable_t` is the core firmware-consumed configuration blob: limits, clocks, voltages, fan behavior, GPIO/I2C wiring, AVFS/aging parameters, PCIe link states, ULV data, and ACG settings.
- `Watermarks_t`, `AvfsTable_t`, `AvfsDebugTable_t`, and `AvfsFuseOverride_t` are additional SMU transfer tables selected via `TABLE_*`.

Dependencies:
- Includes `smu9.h`; relies on fixed-width integer types and whatever that header contributes.
- Uses `#pragma pack(push, 1)` for binary layout stability.

Integration role:
- Host code fills these structures in DRAM and sends them with `SMC_MSG_TransferTableDram2Smu`/`Smu2Dram`.
- Message-side table IDs and flags here must match firmware expectations exactly.

Risks:
- `float` fields in `AvfsTable_t`/`AvfsDebugTable_t` make ABI/compiler assumptions explicit; firmware and host must agree on representation.
- Packed structs plus many array-count macros make silent breakage likely if one side changes counts or field order.
- `#ifdef PPTABLE_V10_SMU_VERSION` is always true in this file as written, so the `uint32_t` fallback layout is effectively dead here.

Study notes:
- Treat this as a firmware contract, not ordinary C data modeling.
- Pay attention to units in comments: MHz, 10KHz, SVI2 VID, Celsius, mOhms, etc.
- The DIDT masks/shifts and margin-removal bits are likely consumed by SMU message handlers elsewhere.
