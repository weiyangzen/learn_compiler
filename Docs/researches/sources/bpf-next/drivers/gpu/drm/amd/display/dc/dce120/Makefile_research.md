# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce120/Makefile

Source group: `group-001393-af8aff7eac18`
Grouped report: `Docs/researches/groups/group-001393-af8aff7eac18_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce120/Makefile`
- Purpose: build fragment for the DCE120 subset.
- Important symbols/configuration: suppresses `-Woverride-init` for `dce120_resource.o`; builds only `dce120_timing_generator.o`; appends it to `AMD_DISPLAY_FILES`.
- Dependencies: same AMD display make infrastructure as other DCE directories.
- Integration role: wires the DCE12 timing-generator implementation into the driver build.
- Risks: warning suppression again applies to a resource file not shown here.
- Study notes: no compressor/scaler objects from DCE120 are visible in this subset.
