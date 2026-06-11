# Research: sources/bpf-next/include/uapi/sound/emu10k1.h

Source group: `group-003887-db9696886946`
Grouped report: `Docs/researches/groups/group-003887-db9696886946_research.md`

## `sources/bpf-next/include/uapi/sound/emu10k1.h`
- Purpose: UAPI for Creative EMU10K1/Audigy FX8010 DSP control: instruction encoding, register/constants map, TRAM access, PCM routing records, GPR control metadata, and debug/ioctl interfaces.
- Important symbols/config: large opcode/register macro sets (`iMAC*`, `FXBUS`, `EXTIN`, `EXTOUT`, `GPR`, `A_GPR`, TRAM macros); info/control structs `snd_emu10k1_fx8010_info`, `snd_emu10k1_fx8010_control_gpr`, `snd_emu10k1_fx8010_code`, `snd_emu10k1_fx8010_tram`, `snd_emu10k1_fx8010_pcm_rec`; ioctl namespace `SNDRV_EMU10K1_IOCTL_*`.
- Dependencies: optionally `<linux/types.h>` under `__linux__`. Uses a local bitmap-declaration macro to avoid depending directly on kernel bitmap helpers.
- Integration role: low-level hwdep ABI for loading/inspecting DSP microcode and wiring mixer/control state on EMU10K1-family cards.
- Risks: very hardware-specific magic-number space; Audigy and non-Audigy instruction/register formats differ. Several structs contain userspace pointers to variable-length arrays/maps, making ioctl marshalling and compat handling tricky. Comments indicate old/new ABI coexistence (`*_old_gpr`).
- Study notes: this is closer to a DSP assembler/control surface than a typical sound API. Start with `snd_emu10k1_fx8010_code` to see what state is programmable, then map back to the opcode/register macro sets.
