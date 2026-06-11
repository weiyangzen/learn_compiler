# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_validate.c

Source group: `group-001821-8103c694ff4e`
Grouped report: `Docs/researches/groups/group-001821-8103c694ff4e_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_validate.c`
- Purpose: security-critical validator and relocator for user-submitted bin CLs, shader records, uniforms, textures, and BO references on VC4 gen `<= 4`.
- Important symbols/deps: tiling/size helpers (`utile_width`, `utile_height`, `size_is_lt`, `vc4_check_tex_size`), packet validators (`validate_*` and `cmd_info[]`), `vc4_validate_bin_cl()`, texture relocation `reloc_tex()`, and shader-record relocation/validation via `validate_gl_shader_rec()` and `vc4_validate_shader_recs()`.
- Risks/study notes: this is whitelist-based validation, so adding new packet types requires updating both packet metadata and per-packet validation logic; correctness is security-sensitive because missed bounds or relocation checks would let the GPU DMA outside authorized GEM BOs.
