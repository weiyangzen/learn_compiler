# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/cn10k_cpt.h

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/cn10k_cpt.h`
- Purpose: CN10K-specific declarations and tiny helpers for completion-code extraction and errata context layout.
- Important symbols: `union cn10k_cpt_hw_ctx`, `struct cn10k_cpt_errata_ctx`, inline `*_get_compcode()` helpers, exported init/flush APIs.
- Dependencies: common OcteonTX2 headers and PF/VF types.
- Integration role: formalizes the CN10K-specific ABI fragments consumed by `cn10k_cpt.c` and higher layers.
- Risks: completion-code extraction assumes the `union otx2_cpt_res_s` backing layout matches either CN10K or CN9K variant chosen by caller.
