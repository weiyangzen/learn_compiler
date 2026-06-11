# Research: sources/bpf-next/drivers/clk/imx/clk-imx8qxp-lpcg.h

Source group: `group-001105-3168e0f97c48`
Grouped report: `Docs/researches/groups/group-001105-3168e0f97c48_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx8qxp-lpcg.h`
- Purpose: register-offset catalog for LPCG blocks in LSIO, Connectivity, and ADMA subsystems.
- Important symbols: macros like `LSIO_PWM_0_LPCG`, `CONN_USDHC_0_LPCG`, `ADMA_LPUART_0_LPCG`, etc., all encoding large block offsets.
- Dependencies: included by `clk-imx8qxp-lpcg.c`; no code or runtime behavior itself.
- Integration role: centralizes MMIO offsets so subsystem clock tables can remain declarative.
- Risks/study notes: pure ABI/config data; any offset mistake propagates directly into wrong register programming.
