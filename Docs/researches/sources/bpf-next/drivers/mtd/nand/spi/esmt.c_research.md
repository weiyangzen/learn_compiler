# Research: sources/bpf-next/drivers/mtd/nand/spi/esmt.c

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/nand/spi/esmt.c`
- Purpose/integration: ESMT vendor support for IDs `0x8c` and `0xc8`, including flexible section-based OOB math, OTP metadata/lock helpers (`f50l1g41lb_*`), and chip tables spanning 1G/2G parts with optional OTP support.
- Dependencies/risks/study: OTP lock flow toggles config bits, manually issues write/program, then must restore config; notable risk is the apparent inverted `if (!ret) return ret;` / `goto out` patterns in OTP lock, which are suspicious control-flow to re-check during source study.
