# Research: sources/bpf-next/arch/mips/include/asm/mach-ath25/ath25_platform.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ath25/ath25_platform.h`
Board-data ABI for ATH25 platforms. It defines the flash-resident `struct ath25_boarddata` with magic/revision/flags, GPIO assignments, frequencies, MAC addresses, and pseudo-PCI identity, plus `struct ar231x_board_config` for MAC/radio handoff. Dependencies include `linux/etherdevice.h` for `ETH_ALEN`; integration-wise this is shared board metadata consumed by early platform and networking code. Risks/study notes: the file explicitly warns that the layout is shared across operating systems and should not change lightly, so structure layout is compatibility-sensitive.
