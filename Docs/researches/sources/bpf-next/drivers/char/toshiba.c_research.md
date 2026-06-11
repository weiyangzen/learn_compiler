# Research: sources/bpf-next/drivers/char/toshiba.c

Source group: `group-001087-40325d1869c8`
Grouped report: `Docs/researches/groups/group-001087-40325d1869c8_research.md`

## `sources/bpf-next/drivers/char/toshiba.c`
- Purpose: Toshiba laptop SMM driver exposing raw-but-filtered SCI/SMM calls through a misc device and optional `/proc/toshiba` status output.
- Important symbols: `tosh_smm()` inline asm trampoline into SMM via port `0xb2`; `tosh_ioctl()` only accepts `TOSH_SMM` and blocks certain HCI subfunctions; `tosh_probe()` verifies BIOS signatures, queries SCI support, derives machine/BIOS/date info, and enables special fan emulation for a few models.
- Dependencies/configuration: legacy BIOS/I/O-port interactions, Toshiba-specific `SMMRegisters` ABI, optional procfs, module param `fn` overriding Fn-key port selection.
- Integration role: low-level escape hatch for user space to invoke vendor firmware functions, with limited guardrails and a single misc node `toshiba`.
- Risks/study notes: explicitly dangerous and hardware-specific; SCI can fail asynchronously per the file header; the ioctl filter only blocks a subset of dangerous HCI accesses, so the interface still exposes substantial firmware control surface.
