# Research: sources/bpf-next/drivers/gpu/drm/amd/include/amd_acpi.h

Source group: `group-001452-c9f29e5cf6e7`
Grouped report: `Docs/researches/groups/group-001452-c9f29e5cf6e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/amd_acpi.h`
Purpose: ABI-style definitions for AMD ACPI control methods used by the GPU driver, especially ATIF, ATPX, ATRM, and ATCS interactions with SBIOS/chipset firmware.

Important symbols/configuration: packed request/response structs such as `atif_verify_interface`, `atif_system_params`, `atif_sbios_requests`, `atif_qbtc_output`, `atcs_pref_req_input`, and UMA/power-shift structures. Function IDs and feature bits define ACPI protocol surfaces: ATIF notifications and BIOS requests, ATPX mux/power controls for hybrid graphics, and ATCS PCIe/UMA/power-shift services. `static_assert`s tie `ATIF_QBTC_MAX_DATA_POINTS` and `atif_qbtc_data_point` layout to external display-core luminance types.

Dependencies: `<linux/types.h>` and external constants/types `MAX_LUMINANCE_DATA_POINTS` and `struct amdgpu_dm_luminance_data`.

Integration role: shared contract header between amdgpu runtime code and firmware ACPI method parsing/calling. It is layout-sensitive and clearly intended to match AML buffer formats exactly.

Risks: because everything is binary protocol facing, field size/order/packing errors would break firmware communication. The cross-header `static_assert`s are valuable but also create a compile-time coupling to display-core brightness-curve definitions. The comments document richer payloads than some visible structs currently expose (for example newer BIOS request payload extensions), so callers must pair structure versions with firmware expectations carefully.

Study notes: this header is more protocol spec than code. The detailed comments are the authoritative map for ARG0/ARG1/OUTPUT semantics and should be read alongside any caller implementation.
