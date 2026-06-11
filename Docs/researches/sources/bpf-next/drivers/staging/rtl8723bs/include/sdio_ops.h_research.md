# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/sdio_ops.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/sdio_ops.h`
- Purpose/role: SDIO bus-operation declarations layered on `sdio_ops_linux.h`. It exports interface-op setup, CMD52/local register helpers, local block read/write, interrupt setup/enable/disable, IPS status query, and TX buffer status queries.
- Risks/study: these APIs sit between generic I/O ops and hardware-specific SDIO register access, so address-space and interrupt-mask correctness are critical. Study together with `rtw_io.h`, `rtl8723b_spec.h`, and `hal_sdio.h`.
