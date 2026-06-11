# Research: sources/bpf-next/drivers/power/sequencing/pwrseq-thead-gpu.c

Source group: `group-003100-dde77b98c11f`
Grouped report: `Docs/researches/groups/group-003100-dde77b98c11f_research.md`

## `sources/bpf-next/drivers/power/sequencing/pwrseq-thead-gpu.c`
- Purpose: auxiliary `pwrseq` provider for the TH1520 GPU power-up/down sequence, coordinating a parent-owned `gpu-clkgen` reset with consumer-owned GPU clocks and GPU reset.
- Important symbols: `struct pwrseq_thead_gpu_ctx` caches provider state plus matched consumer resources; `pwrseq_thead_gpu_enable()` orders `clk_bulk_prepare_enable()` -> deassert clkgen reset -> `udelay(1)` -> deassert GPU reset; `pwrseq_thead_gpu_disable()` reverses this; `pwrseq_thead_gpu_match()` binds only `thead,th1520-gpu` consumers whose `power-domains` entry points at the parent AON node with `TH1520_GPU_PD`.
- Dependencies/configuration: Linux auxiliary bus, clock/reset frameworks, OF graph parsing, `linux/pwrseq/provider.h`, and DT binding constants from `thead,th1520-power.h`.
- Integration role: registered as auxiliary device `th1520_pm_domains.pwrseq-gpu`; exposes one target, `"gpu-power"`, backed by unit `"gpu-power-sequence"`, so a GPU driver can request the sequence by target name.
- Risks: consumer resources are manually allocated and cached for one consumer only; the code assumes pwrseq core serializes matching/use. `enable()`/`disable()` hard-fail with `-ENODEV` until a match succeeds. Timing guarantee is encoded as a fixed `udelay(1)`, so correctness depends on the documented worst-case clock assumption remaining true.
- Study notes: the key detail is split resource ownership across two DT nodes; `match()` is the bridge that converts a generic power-sequence request into concrete GPU clocks/reset handles.
