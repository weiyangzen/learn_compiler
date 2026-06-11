# Research: sources/bpf-next/arch/powerpc/platforms/44x/ebony.c

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/platforms/44x/ebony.c`
Purpose: Ebony board support with simple OF device probing, RTC instantiation, PCI resource reassignment, and machine descriptor setup.
Key symbols/config: `ebony_of_bus`, `ebony_device_probe()`, `ebony_probe()`, `define_machine(ebony)`.
Dependencies/integration: uses OF platform bus probing, `of_instantiate_rtc()`, UIC IRQ tree, and 4xx restart path.
Risks/study notes: intentionally minimal; most platform behavior is delegated to generic 44x infrastructure and DT description.
