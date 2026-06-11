# Research: sources/bpf-next/drivers/media/rc/Kconfig

Source group: `group-002229-86663a9ba239`
Grouped report: `Docs/researches/groups/group-002229-86663a9ba239_research.md`

## `sources/bpf-next/drivers/media/rc/Kconfig`
- Purpose: top-level configuration menu for remote-control core, decoders, and device drivers.
- Important symbols: `RC_CORE`, `BPF_LIRC_MODE2`, `LIRC`, `RC_DECODERS`, `RC_DEVICES`, plus many individual decoder/device options.
- Dependencies: strong gating by `INPUT`, `USB`, `OF`, `GPIOLIB`, `LIRC`, `PWM`, architecture symbols, and `COMPILE_TEST`.
- Integration role: defines the feature matrix for rc-core, raw IR decoder modules, LIRC character-device support, BPF hooks, and hardware backends.
- Risks: `BPF_LIRC_MODE2` is deliberately restricted to `RC_CORE=y` and `LIRC`, so module/builtin combinations matter; many drivers compile under `COMPILE_TEST` without runtime guarantees.
- Study notes: this file cleanly separates protocol decoders from physical receivers/transmitters, matching the rc-core architecture.
