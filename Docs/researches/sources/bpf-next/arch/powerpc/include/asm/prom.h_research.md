# Research: sources/bpf-next/arch/powerpc/include/asm/prom.h

Source group: `group-000815-9a6350878ba7`
Grouped report: `Docs/researches/groups/group-000815-9a6350878ba7_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/prom.h`
Purpose: Open Firmware / flattened device tree and PAPR capability definitions for PowerPC boot/platform code.

Important symbols/configuration: FDT token constants (`OF_DT_*`), `struct boot_param_header`, DMA-window parser, DRC info parser/state, and large sets of option-vector bits (`OV1_*` through `OV6_*`, especially `OV5_*` PAPR features).

Dependencies: firmware capability checks, OF `device_node`/`property`, big-endian types.

Integration role: describes the boot-time DT blob format passed from firmware/kexec and the negotiated architecture-capability vocabulary used with PAPR/Open Firmware.

Risks: comments reflect compatibility-sensitive firmware contracts; option-vector bit encodings are overloaded into `firmware_has_feature()` validation, so values are ABI-critical. Typo “retreival” is harmless but shows this is long-lived legacy surface.

Study notes: `OV5_*` encodings combine vector index and feature bits via `OV5_FEAT()`/`OV5_INDX()`; `MIN_RMA` establishes a hard minimum for CAS negotiation.
