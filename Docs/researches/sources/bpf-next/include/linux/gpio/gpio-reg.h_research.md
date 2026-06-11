# Research: sources/bpf-next/include/linux/gpio/gpio-reg.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/gpio/gpio-reg.h`
- Purpose: tiny API for a register-backed GPIO helper implementation.
- Important symbols/config: `gpio_reg_init()` takes register base, line count/base/label, default direction/output masks, optional names, IRQ domain, and IRQ array; `gpio_reg_resume()` resumes/restores state.
- Dependencies/integration: integrates `device`, `irq_domain`, and returns a ready `gpio_chip *`.
- Risks: the header is minimal; exact register semantics and ownership are external, so callers need implementation knowledge not present here.
- Study notes: unlike `gpio/generic.h`, this exposes a one-shot constructor rather than a public state struct.
