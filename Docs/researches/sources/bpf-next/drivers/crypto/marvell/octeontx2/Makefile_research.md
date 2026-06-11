# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/Makefile

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/Makefile`
- Purpose: build wiring for OcteonTX2/CN10K CPT common, PF, and VF modules.
- Important symbols: `rvu_cptcommon.o`, `rvu_cptpf.o`, `rvu_cptvf.o` object lists and extra include path via `ccflags-y`.
- Dependencies: `CONFIG_CRYPTO_DEV_OCTEONTX2_CPT` and networking AF headers under `drivers/net/ethernet/marvell/octeontx2/af`.
- Integration role: shows OcteonTX2 driver split into shared hardware/common logic plus PF/VF modules, and that it reuses RVU mailbox infrastructure.
- Risks: include-path dependency on AF headers means crypto driver build is coupled to OcteonTX2 networking infrastructure.
