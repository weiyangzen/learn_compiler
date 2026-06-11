# Research: sources/bpf-next/include/linux/spi/spi-fsl-dspi.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/spi/spi-fsl-dspi.h`
Small platform-data header for Freescale DSPI. `struct fsl_dspi_platform_data` exposes bus number, chip-select count, and two delay parameters (`sck_cs_delay`, `cs_sck_delay`). Integration role is static controller configuration supplied by platform code. Study note: delays are controller-specific timing policy; the header does not define units or validation behavior.
