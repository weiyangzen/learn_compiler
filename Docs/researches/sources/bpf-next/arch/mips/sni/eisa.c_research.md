# Research: sources/bpf-next/arch/mips/sni/eisa.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/sni/eisa.c`
- Purpose/integration: minimal virtual EISA root device used when no dedicated EISA bridge driver exists.
- Key symbols/deps: `eisa_root_dev`, `eisa_bus_root`, and `sni_eisa_root_init()` registering the platform device then calling `eisa_root_register()`.
- Risks/study notes: the success check in `sni_eisa_root_init()` appears inverted: `if (!r) return r;` returns immediately on successful `platform_device_register()`, so the rest of setup is skipped. That looks like a real logic bug in the visible code.
