# Research: sources/bpf-next/include/video/sstfb.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/video/sstfb.h`
Legacy 3Dfx Voodoo framebuffer hardware header with debug macros, PCI init bits, MMIO register offsets, 2D/BitBLT/DAC constants, default init register compositions, ioctl numbers, and driver-private structs (`pll_timing`, `dac_switch`, `sstfb_par`). Dependencies include fb, PCI, and DAC-specific runtime callbacks; risks are direct register programming, hardware-version differences buried in comments/macros, debug macro behavior changing callsites, and ioctl ABI persistence.
