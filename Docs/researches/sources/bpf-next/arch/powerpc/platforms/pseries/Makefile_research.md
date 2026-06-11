# Research: sources/bpf-next/arch/powerpc/platforms/pseries/Makefile

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/Makefile`
- Purpose: build manifest for pSeries objects and config-conditioned compilation.
- Important symbols/config: `ccflags-$(CONFIG_PPC_PSERIES_DEBUG) += -DDEBUG` globally enables debug logging. Core objects always include hypervisor, RTAS, PCI, hotplug, firmware, and platform setup code; many optional objects are tied to `CONFIG_*` switches.
- Dependencies/integration: maps Kconfig symbols to translation units, including this subset’s `hvCall.o`, `dlpar.o`, `dtl.o`, `cmm.o`, `eeh_pseries.o`, `htmdump.o`, `ibmebus.o`, `io_event_irq.o`, `cc_platform.o`, `hvconsole.o`, `hvcserver.o`.
- Risks/study notes: `KASAN_SANITIZE_ras.o := n` and `KASAN_SANITIZE_kexec.o := n` document real-mode safety constraints.
