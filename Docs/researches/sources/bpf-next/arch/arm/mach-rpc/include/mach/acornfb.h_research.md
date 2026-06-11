# Research: sources/bpf-next/arch/arm/mach-rpc/include/mach/acornfb.h

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-rpc/include/mach/acornfb.h`
Architecture-specific framebuffer helpers: bandwidth validation against VRAM/DRAM limits and PLL/divisor calculation for VIDC20 timings. Important study note is that this encodes hardware timing policy inline, using globals like `current_par`; changes here affect display signal generation directly.
