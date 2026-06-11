# Research: sources/bpf-next/drivers/media/platform/ti/vpe/sc.h

Source group: `group-002222-bfb945dd41b3`
Grouped report: `Docs/researches/groups/group-002222-bfb945dd41b3_research.md`

## `sources/bpf-next/drivers/media/platform/ti/vpe/sc.h`
Purpose: scaler register map, limits, runtime state container, and public helper declarations.

Important symbols/configuration: a large set of `CFG_SC*` offsets and field masks, feature bits like `CFG_SC_BYPASS`, `CFG_DCM_2X`, `CFG_DCM_4X`, `CFG_USE_RAV`; geometry limits `SC_MAX_PIXEL_WIDTH/HEIGHT`; coefficient-memory constants `SC_NUM_PHASES`, `SC_H_NUM_TAPS`, `SC_V_NUM_TAPS`, `SC_COEF_SRAM_SIZE`; and `struct sc_data` tracking mapped registers plus which coefficient SRAM contents are currently loaded.

Dependencies: platform-device/resource types through struct fields and function signatures.

Integration role: hardware contract layer for the scaler helper. Consumers of `sc.c` rely on these macros to understand the shadow register packing and coefficient SRAM dimensions.

Risks: register layout is dense and easy to misuse. `SC_COEF_SRAM_SIZE` and tap-alignment constants are ABI-critical for DMA payload sizing.

Study notes: this header is best read alongside `sc.c` and `sc_coeff.h`; by itself it mostly serves as a field dictionary.
