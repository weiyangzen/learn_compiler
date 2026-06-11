# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v6_0.h

Source group: `group-001357-88f3613f29ae`
Grouped report: `Docs/researches/groups/group-001357-88f3613f29ae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v6_0.h`
Purpose: Public declaration header for SDMA 6.0 symbols.

Important symbols/configuration:
- `extern const struct amd_ip_funcs sdma_v6_0_ip_funcs;`
- `extern const struct amdgpu_ip_block_version sdma_v6_0_ip_block;`

Dependencies:
- Exposes both the raw IP function table and the versioned IP block descriptor, unlike the 5.x headers.

Integration role:
- Lets other amdgpu code reference either the generic IP callbacks or the registered block descriptor.

Risks:
- As with the other headers, consumers must supply the relevant amdgpu type declarations before inclusion.

Study notes:
- The extra `sdma_v6_0_ip_funcs` export suggests some callers may need direct access to the function table, not just the version wrapper.
