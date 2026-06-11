# Research: sources/bpf-next/arch/mips/mobileye/board-epm5.its.S

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mobileye/board-epm5.its.S`
- Purpose: FIT image configuration fragment adding the EyeQ5 EPM5 board DTB.
- Important symbols/config: defines `fdt-mobileye-epm5` image using `/incbin/("boot/dts/mobileye/eyeq5-epm5.dtb")`, SHA1 hash, and a default `conf-1` tying `kernel` to this FDT.
- Dependencies/integration: intended to be combined with a broader FIT image description where the `kernel` image already exists.
- Risks/study notes: string says `"Mobileeye MP5 Device Tree"`/`"Mobileye EPM5 Linux kernel"`; image naming consistency matters to boot tooling.
