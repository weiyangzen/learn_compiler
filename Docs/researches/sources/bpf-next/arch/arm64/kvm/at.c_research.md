# Research: sources/bpf-next/arch/arm64/kvm/at.c

Source group: `group-000735-3087f17ddfb8`
Grouped report: `Docs/researches/groups/group-000735-3087f17ddfb8_research.md`

## `sources/bpf-next/arch/arm64/kvm/at.c`
- Purpose: emulation and fast-path handling for trapped ARM `AT` translation instructions, plus reusable guest stage-1 page-table walking and descriptor update helpers.
- Important symbols/config:
  - `struct s1_walk_info` / `struct s1_walk_result` drive software stage-1 walks.
  - `setup_s1_walk()` derives regime, granule, input/output address size, `TTBR`, `TCR/TCR2`, HPD/PIE/POE/PAN state, and whether stage-2 must participate.
  - `walk_s1()` performs descriptor traversal, optional nested stage-2 translation, AF setting, and final PA/result extraction.
  - `compute_s1_permissions()` and helpers model direct, indirect (PIE), hierarchical, and overlay (POE) permission rules.
  - `compute_par_s1()` / `compute_par_s12()` synthesize architectural `PAR_EL1`.
  - `__kvm_at_s1e01_fast()` uses hardware `AT` after temporarily restoring guest MMU context; `handle_at_slow()` is the software fallback.
  - `__kvm_at_s1e2()`, `__kvm_at_s12()`, `__kvm_translate_va()`, `__kvm_find_s1_desc_level()` expose higher-level translation services.
  - `__kvm_at_swap_desc()` atomically updates guest descriptors using LSUI, LSE, or LL/SC.
- Dependencies:
  - Uses guest sysreg state, nested stage-2 walker (`kvm_walk_nested_s2`), memslot/HVA translation, SRCU, MMU lock, and privileged uaccess helpers.
  - Feature decisions depend on guest-visible ID registers and EL2 control bits, not just host hardware.
- Integration role:
  - Bridges architectural translation instructions and KVM’s software view of guest page tables.
  - Also serves as a low-level VA translation utility for other KVM code that needs accurate guest S1 semantics.
- Risks:
  - This file encodes a large amount of ARM architectural detail: LPA/LPA2, 52-bit PA, endianness, HPD, PIE/POE, PAN/PAN3, overlay permissions, memory attribute combination, and nested S2 composition.
  - Fast path is opportunistic; failures or races intentionally fall back to software walking.
  - Descriptor AF updates race with guest memory and rely on CAS-style retries plus writable memslot checks.
- Study notes:
  - Separate the problem into three phases: derive walk parameters, perform S1 walk, then compute permissions/`PAR_EL1`.
  - `compute_par_s12()` is the key place where S1 and S2 memory attributes/shareability are merged.
  - The `__kvm_at_swap_desc()` path matters for correctness because the walker may set `PTE_AF` as part of emulation.
