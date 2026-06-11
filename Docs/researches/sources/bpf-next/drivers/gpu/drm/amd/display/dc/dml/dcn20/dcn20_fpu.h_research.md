# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/dcn20_fpu.h

Source group: `group-001398-e55c814282cf`
Grouped report: `Docs/researches/groups/group-001398-e55c814282cf_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn20/dcn20_fpu.h`
- Purpose: public interface for DCN2.x FPU-contained helpers.
- Important symbols: declarations for pipe population, writeback arbitration, DLG/WM calculation, bounding-box update/cap/patch, DCN20/DCN21 bandwidth validation, WM range programming, DPPCLK adjustment, and DCN2.01 writeback population.
- Dependencies: includes `core_types.h`; requires many forward-declared DC/DML structs and enums from the wider display stack.
- Integration role: defines the callable surface that non-FPU files use after entering FP protection, partitioned by concern: translation, validation, clock-table patching, and watermark setup.
- Risks: the header exposes a wide, generation-mixed API surface (`dcn20_*`, `dcn21_*`, `dcn201_*`), so callers must select the right entry point for the ASIC/version path.
- Study notes: useful as an index into `dcn20_fpu.c`; the naming split mirrors the architectural split between DCN2.0 generic behavior and DCN2.1-specific watermark/bounding-box handling.
