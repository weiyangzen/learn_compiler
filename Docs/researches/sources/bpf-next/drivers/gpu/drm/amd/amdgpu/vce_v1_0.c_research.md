# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vce_v1_0.c

Source group: `group-001362-962fb1c9343d`
Grouped report: `Docs/researches/groups/group-001362-962fb1c9343d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vce_v1_0.c`
- First-gen VCE encode backend with two rings, explicit firmware-signature loading (`vce_v1_0_load_fw_signature`), FW validation via `keyselect`, and a hardware workaround that forces the VCPU BO into a 32-bit GPU address via reserved GART mappings.
- Uses `amdgpu_vce_*` common ring/IB helpers, legacy IRQ `167`, low-level GART APIs, and ASIC-specific chip ID matching for Tahiti/Verde/Pitcairn; `sw_init` resumes VCE memory, injects the signature into the VCPU BO, ensures a low address, then initializes both encode rings.
- Risks/study notes: this is the most bespoke VCE generation here, with hard ASIC whitelists, fixed firmware layout assumptions, and address-space constraints that can fail independently of normal ring bring-up.
