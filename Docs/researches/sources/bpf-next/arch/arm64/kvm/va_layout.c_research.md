# Research: sources/bpf-next/arch/arm64/kvm/va_layout.c

Source group: `group-000740-bb3b0e9d93d9`
Grouped report: `Docs/researches/groups/group-000740-bb3b0e9d93d9_research.md`

## `sources/bpf-next/arch/arm64/kvm/va_layout.c`
Builds and patches the EL2 virtual-address layout used by KVM hyp code on arm64.

- Purpose: derive a hypervisor VA tagging scheme, compute `hyp_physvirt_offset`, relocate `.hyp.reloc` references, and generate alternative instruction sequences that translate kernel VA to hyp VA or embed fixed constants.
- Important symbols/configuration: `tag_lsb`, `tag_val`, `va_mask`, `__early_kern_hyp_va()`, `kvm_hyp_va_bits()`, `kvm_compute_layout()`, `kvm_apply_hyp_relocations()`, `kvm_update_va_mask()`, `kvm_patch_vector_branch()`, `generate_mov_q()`, `kvm_get_kimage_voffset()`, `kvm_compute_final_ctr_el0()`.
- Dependencies: memory layout symbols (`__hyp_text_start`, `__hyp_idmap_text_start`, relocation section bounds), alternative patching, AArch64 instruction encoders, randomization config, and host address-space properties.
- Integration role: this is low-level EL2 bring-up machinery; later hyp code assumes the computed VA transform and relocation fixups are correct.
- Risks: address-tag math is architecture-sensitive and tightly coupled to VA-bit assumptions; wrong patch sequences would break EL2 entry or hardening vectors catastrophically. The code deliberately NOPs translation in VHE or degenerate layouts, so feature-dependent paths matter.
- Study notes: read this with the arm64 hyp mapping model in mind. The five-instruction pattern in `kvm_update_va_mask()` is especially important because it codifies the runtime VA transform.
