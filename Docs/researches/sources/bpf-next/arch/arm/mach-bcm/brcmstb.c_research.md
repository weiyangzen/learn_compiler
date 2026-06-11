# Research: sources/bpf-next/arch/arm/mach-bcm/brcmstb.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-bcm/brcmstb.c`
- Purpose and role: Broadcom STB machine descriptor and shared debug-macro state.
- Key symbols/config: global `brcmstb_uart_config[3]` in `.data`, compat list `"brcm,bcm7445"` / `"brcm,brcmstb"`.
- Dependencies, risks, study notes: the `.data` placement is deliberate so early debug state reinitializes on each boot.
