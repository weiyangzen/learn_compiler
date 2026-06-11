# Research: sources/bpf-next/arch/arm/mach-omap2/omap-secure.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap-secure.c`
- Purpose: secure monitor / OP-TEE interop layer for OMAP low-power, secure RAM save, RX-51 PPA calls, and secure PM notifiers.
- Important symbols: `omap_secure_dispatcher()`, `omap_smccc_smc()`, `omap_smc1()`, `omap_secure_ram_reserve_memblock()`, `omap3_save_secure_ram()`, `rx51_secure_dispatcher()`, `omap_secure_init()`.
- Dependencies: ARM SMCCC, legacy ROM-style SMC assembly helpers, memblock stealing, CPU PM notifier chain, DT `/firmware/optee` presence check.
- Integration role: abstracts two secure-call paths: OP-TEE/SMCCC for newer setups and legacy ROM monitor APIs otherwise; PM notifier refreshes ROM return address after cluster resume on secure OMAP4.
- Risks: uses per-CPU static argument buffers and full cache flushes; OP-TEE presence check only tests DT node availability, not driver handshake; secure RAM size API has fixed magic size contract.
- Study notes: RX-51 path differs materially (`smc #1`, `nargs+1`, IRQ/FIQ disable).
