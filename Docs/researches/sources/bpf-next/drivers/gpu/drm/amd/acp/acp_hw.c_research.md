# Research: sources/bpf-next/drivers/gpu/drm/amd/acp/acp_hw.c

Source group: `group-001317-93165e496d8c`
Grouped report: `Docs/researches/groups/group-001317-93165e496d8c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/acp/acp_hw.c`
Small ACP hardware gatekeeper: `amd_acp_hw_init()` defaults to `ACP_MODE_I2S`, conditionally reads `mmACP_AZALIA_I2S_SELECT` for ACP version 2.2 via `cgs_read_register()`, and returns `-ENODEV` unless the mode remains I2S. Dependencies are the CGS register interface from `acp_gfx_if.h` plus generic kernel headers. Integration role is early capability/mode validation before ACP use. Risk is narrow hardware support and version-specific behavior; study note: this file is a policy check, not a full ACP driver.
