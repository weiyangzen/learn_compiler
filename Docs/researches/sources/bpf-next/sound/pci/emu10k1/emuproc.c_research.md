# Research: sources/bpf-next/sound/pci/emu10k1/emuproc.c

Source group: `group-004246-b5c4c083fe7d`
Grouped report: `Docs/researches/groups/group-004246-b5c4c083fe7d_research.md`

## `sources/bpf-next/sound/pci/emu10k1/emuproc.c`

- Purpose: exposes driver/hardware state through `/proc/asound`, including routing, S/PDIF status, DSP code/data dumps, voice usage, and debug register access.
- Important symbols:
  - `snd_emu10k1_proc_read()` prints card type, TRAM sizes, FX send routing/amounts, I/O channel naming, and EFX capture source mapping.
  - `snd_emu10k1_proc_spdif_read()` and `_proc_spdif_status()` decode S/PDIF receiver status for SB/Audigy and FPGA-based E-MU cards.
  - `snd_emu10k1_proc_acode_read()` disassembles FX8010 microcode using `disasm_*_reg()`.
  - `snd_emu10k1_fx8010_read()` exposes raw GPR/TRAM/code register windows as binary proc files.
  - `snd_emu10k1_proc_init()` creates the proc entries.
- Dependencies/configuration:
  - Depends on register accessors (`snd_emu10k1_ptr_read`, `snd_emu10k1_efx_read`, `snd_emu1010_fpga_*`) and many card capability flags.
  - `CONFIG_SND_DEBUG` gates extra mutable proc nodes for raw IO/PTR register inspection and FPGA route dumps.
- Integration role:
  - Diagnostic surface for developers/users to inspect live DSP routing, clocking, capture masks, and resource allocation without changing runtime behavior.
- Risks:
  - Debug write handlers can directly modify IO and PTR registers; they are powerful and unsafe outside expert use.
  - Disassembly/rendering logic is tied to precise register maps for SB Live/Audigy; map drift would produce misleading output.
- Study notes: the proc output mirrors several runtime control concepts from `emupcm.c` and `io.c`; useful cross-reference for understanding FX bus naming and capture masks.
