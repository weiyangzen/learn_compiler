# Research: sources/bpf-next/drivers/media/pci/cobalt/m00473_freewheel_memmap_package.h

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cobalt/m00473_freewheel_memmap_package.h`
- Purpose: generated ABI for the freewheel block.
- Important symbols: `ctrl`, `status`, `active_length`, `total_length`, `data_width`, `output_color`, `clk_freq`; enable and force-freewheel masks.
- Dependencies: input streaming startup and IRQ recovery path.
- Integration role: synthesizes/pass-throughs video timing when input is unstable or absent.
- Study notes: `clk_freq` is also used to derive clock-loss thresholds.
