# Research: sources/bpf-next/drivers/memory/fsl-corenet-cf.c

Source group: `group-002274-c2a4194b8879`
Grouped report: `Docs/researches/groups/group-002274-c2a4194b8879_research.md`

## `sources/bpf-next/drivers/memory/fsl-corenet-cf.c`
- Purpose: Freescale/NXP CoreNet coherency fabric error-reporting driver; decodes fabric error capture registers on interrupt and logs critical failures.
- Important symbols/config: `struct ccf_info` distinguishes CCF1 vs CCF2 layouts; `ccf_irq()` parses `errdet`, `cecar`, address, and source ID; T1040-specific behavior is detected via undocumented `CCF_BRR`.
- Dependencies/integration: platform driver with OF match on `fsl,corenet1-cf` / `fsl,corenet2-cf`; big-endian MMIO helpers are used throughout.
- Risks/study notes: logging is rate-limited, so repeated failures may lose detail; T1040 feature detection depends on an undocumented register; interrupt-enable semantics differ between CCF1 and CCF2 and are encoded explicitly in probe/remove.
