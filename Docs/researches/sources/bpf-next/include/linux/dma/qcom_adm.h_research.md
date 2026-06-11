# Research: sources/bpf-next/include/linux/dma/qcom_adm.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma/qcom_adm.h`
Purpose: minimal peripheral config struct for Qualcomm ADM DMA.

Important symbols: `struct qcom_adm_peripheral_config` with `crci` and `mux`. Dependencies are only fixed-width integers.

Integration role: client code can pass controller request/channel-routing information into the ADM DMA engine. Risk is negligible from this header alone.

Study notes: extremely thin, likely intended for embedding in a larger slave-config path.
