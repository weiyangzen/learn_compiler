# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/siena_sriov.h

Source group: `group-002648-e15d61ea3732`
Grouped report: `Docs/researches/groups/group-002648-e15d61ea3732_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/siena_sriov.h`
Provides Siena-specific SR-IOV constants and function declarations. The key configuration is the VI mapping model (`EFX_VI_SCALE_MAX`, `EFX_VI_BASE`, `EFX_VF_COUNT_MAX`) and buffer-table reservation sizing via `EFX_MAX_VF_EVQ_SIZE` and `EFX_VF_BUFTBL_PER_VI`. It integrates the PF core with optional SR-IOV support and offers `efx_siena_sriov_enabled()` when `CONFIG_SFC_SIENA_SRIOV` is set. Study note: these constants are hardware-facing; incorrect values would break VF VI decoding and buffer-table layout.
