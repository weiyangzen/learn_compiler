# Research: sources/bpf-next/drivers/bluetooth/btintel.h

Source group: `group-001072-834cdd0698b2`
Grouped report: `Docs/researches/groups/group-001072-834cdd0698b2_research.md`

## `sources/bpf-next/drivers/bluetooth/btintel.h`
Purpose: shared Intel Bluetooth ABI/header for transport drivers. It defines firmware/version structures, TLV IDs, CNVi/CNVr decoding helpers, device flags, SAR/DDC command payloads, and public APIs/stubs.

Important symbols/configuration:
- TLV namespace (`INTEL_TLV_*`) and extraction macros like `INTEL_HW_PLATFORM`, `INTEL_HW_VARIANT`, `INTEL_CNVX_TOP_TYPE/STEP/PACK_SWAB`.
- On-wire structs are packed and effectively ABI-critical: `intel_version`, `intel_version_tlv`, `intel_boot_params`, `intel_bootup`, `intel_secure_send_result`, `intel_reset`, `intel_offload_use_cases`, `btintel_cp_ddc_write`, `btintel_sar_inc_pwr`.
- Runtime state lives in `struct btintel_data` with bitmap flags and optional `acpi_reset_method`.
- Build gating is via `CONFIG_BT_INTEL` or `CONFIG_BT_INTEL_PCIE`; otherwise inline stubs return `-EOPNOTSUPP`/`-ENODEV`.

Dependencies:
- Bluetooth core types (`struct hci_dev`, `bdaddr_t`, `struct sk_buff`), regmap, bitmap/wait-bit infrastructure.

Integration role:
- Used by both generic Intel support and the PCIe transport.
- Encodes the handshake contract between transport IRQ/event code and common setup code via flag helpers and exported function prototypes.

Risks:
- Stub prototypes are not fully signature-matched in every case; callers must be compiled only through the intended config paths.
- Many structures map directly to firmware responses; any packing or field-order drift would break runtime interoperability.

Study notes:
- This file is the quickest map of Intel feature areas: boot/reset, TLV firmware identity, telemetry, PPAG/SAR, and transport synchronization flags.
- The flag macros explain how `btintel.c` blocks on asynchronous firmware events without explicit completions.
