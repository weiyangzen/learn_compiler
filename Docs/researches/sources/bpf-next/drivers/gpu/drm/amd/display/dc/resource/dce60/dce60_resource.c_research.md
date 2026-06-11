# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce60/dce60_resource.c

Source group: `group-001440-ae73909db134`
Grouped report: `Docs/researches/groups/group-001440-ae73909db134_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce60/dce60_resource.c`
- Purpose: implements the older DCE6.x resource pools for several variants (`dce60`, `dce61`, `dce64`), including analog VGA paths, software I2C support, and generation-specific caps for pipe/audio/DDC counts.
- Important symbols/config: `res_cap`, `res_cap_61`, `res_cap_64` encode the SKU differences; `dce60_construct()`, `dce61_construct()`, and `dce64_construct()` are mostly parallel initializers; `link_enc_feature` limits HDMI pixel clock to 297 MHz and advertises HBR2/TPS3.
- Dependencies: depends on many DCE6-specific constructors (`dce60_timing_generator_construct`, `dce60_mem_input_construct`, `dce60_transform_construct`, `dce60_opp_construct`, `dce60_ipp_construct`) plus generic helpers from `dce100_resource.c` for validation and stream-to-context mapping.
- Integration role: sets up three PLL resources with special handling when an external DP clock source exists, creates both HW and SW I2C engines for each DDC line, and routes VGA connectors through analog stream/link encoder paths when `ENGINE_ID_DACA/DACB` is involved.
- Risks: large copy-pasted constructors for 6.0/6.1/6.4 raise drift risk; PLL allocation rules differ subtly by variant, especially comments about PLL0 being DP-only on 6.0/6.4; plane caps are restrictive (`fp16 = false`, no scaling), so callers must not assume later-generation flexibility.
- Study notes: this file shows the pre-DCE8 model clearly: more analog legacy handling, software I2C creation, and reuse of DCE11 object wrapper types around older hardware-specific constructors.
