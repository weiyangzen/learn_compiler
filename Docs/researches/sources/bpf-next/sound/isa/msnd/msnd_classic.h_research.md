# Research: sources/bpf-next/sound/isa/msnd/msnd_classic.h

Source group: `group-004230-f65226c342c4`
Grouped report: `Docs/researches/groups/group-004230-f65226c342c4_research.md`

## `sources/bpf-next/sound/isa/msnd/msnd_classic.h`
- Purpose: Classic-specific hardware definitions: I/O width, reset/block-select registers, queue sizes, SMA layout, firmware names, and branding.
- Important configuration: `DSP_NUMIO`, `HP_MEMM/HP_DSPR/HP_PROR/HP_BLKS`, `DAR_BUFF_SIZE`, `DSPQ_DATA_BUFF`, Classic SMA offsets like `SMA_wCurrMastVolLeft`, and firmware files `msndinit.bin` / `msndperm.bin`.
- Integration role: selected by `MSND_CLASSIC` paths in the shared driver to specialize probe/reset, memory banking, IRQ programming, and mixer/MMIO field layout.
- Dependencies: layered on top of the common command/message definitions from [`msnd.h`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/msnd/msnd.h).
- Risks: Classic and Pinnacle SMA layouts differ substantially; using the wrong header would write the wrong shared-memory fields. Several timings (`TIME_PRO_RESET_*`) are magic constants with no validation in this file.
- Study notes: compare against [`msnd_pinnacle.h`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/msnd/msnd_pinnacle.h) to see which offsets are variant-sensitive.
