# Research: sources/bpf-next/arch/powerpc/include/asm/cpm2.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/cpm2.h`
Purpose: CPMv2 counterpart to `cpm1.h`, covering command encodings, baud/clock setup, parameter RAM layouts, FCC/IDMA/I2C/SMC/SCC definitions, and pin/clock-routing helpers for later Freescale parts. It is another large hardware ABI map.
Key symbols/config: `CPM_CR_*`, `mk_cr_cmd`, `cpm2_reset`, `__cpm2_setbrg`, `cpm_setbrg`, `cpm2_fastbrg`, many `PROFF_*` offsets, `fccp_t`, `fcc_enet_t`, `idma_t`, `idma_bd_t`, `cpm2_clk_setup`, `cpm2_set_pin`.
Integration/risk/study: Similar risks as CPM1, but broader due to FCC and IDMA coverage plus clock-routing macros (`CMXFCR_*`, `CMXSCR_*`). The generated clock-route macros tied to board-provided `F*_RXCLK/TXCLK` are especially configuration-sensitive.
