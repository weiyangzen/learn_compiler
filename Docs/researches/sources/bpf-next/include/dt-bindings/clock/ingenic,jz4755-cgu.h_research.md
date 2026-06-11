# Research: sources/bpf-next/include/dt-bindings/clock/ingenic,jz4755-cgu.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/ingenic,jz4755-cgu.h`
JZ4755 extends the Ingenic flat enum with extra buses (`H0CLK/H1CLK`), audio/video/IPU blocks, and auxiliary CPU/media engines. Integration is conventional for the CGU driver, and the risk is mostly semantic overload in names like `MMC`, `MMC0`, and `MMC1` that represent related but distinct clock nodes.
