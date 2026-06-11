# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/oss_1_0_d.h

Source group: `group-001512-4920b0a0eb3d`
Grouped report: `Docs/researches/groups/group-001512-4920b0a0eb3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/oss_1_0_d.h`
- Purpose: flat register-address map for the AMD OSS 1.0 block. It is a pure macro header: no types, functions, or inline helpers.
- Important symbols: `ixCLIENT{0..3}_*` indexed registers for security/key/session-ish client blocks; `mmIH_*` interrupt handler ring/control registers; `mmHDP_*` host data path and XDP/P2P registers; `mmSRBM_*` system register bus manager controls/status; `mmDMA_*` legacy DMA engine ring/control registers; `mmSEM_*`, `mmCP_CONFIG`, `mmUVD_CONFIG`, `mmVCE_CONFIG`, `mmCC_*`.
- Dependencies/configuration: meant to pair with bitfield headers such as `oss_1_0_sh_mask.h` and with downstream MMIO accessors. The `mm*` vs `ix*` split matters: these are different register namespaces/paths.
- Integration role: this is effectively ABI-like hardware metadata for driver code that programs OSS 1.0 hardware. Higher-level engine init, ring setup, interrupt handling, reset, and debug code will key off these numeric offsets.
- Risks: hardware-version specificity is absolute; using these constants with the wrong ASIC family would silently target wrong registers. Many register groups expose HI/LO address halves and ring pointers, so address width, alignment, and endianness mistakes are easy. The file also contains many reserved/XDP mailbox ranges where accidental writes would be hard to reason about.
- Study notes: the file clusters naturally into IH, HDP/XDP, SRBM, SEM, and DMA areas. Compared with OSS 2.0, this header looks older/smaller: one `DMA_GFX_*` block instead of the later `SDMA0/1` register sets.
