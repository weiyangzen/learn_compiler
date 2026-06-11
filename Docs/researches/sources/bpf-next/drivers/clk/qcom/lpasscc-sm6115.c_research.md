# Research: sources/bpf-next/drivers/clk/qcom/lpasscc-sm6115.c

Source group: `group-001157-4c3f638a6a3c`
Grouped report: `Docs/researches/groups/group-001157-4c3f638a6a3c_research.md`

## `sources/bpf-next/drivers/clk/qcom/lpasscc-sm6115.c`
- Purpose: reset-only LPASSCC/LPASSAUDIOCC driver for SM6115.
- Important symbols: each reset entry includes a `udelay = 500`, unlike some simpler reset maps; two separate descriptors are selected through OF match data.
- Dependencies: QCOM reset framework via `common.h`/`reset.h`; probe uses `qcom_cc_probe_by_index()`.
- Integration role: either `qcom,sm6115-lpassaudiocc` or `qcom,sm6115-lpasscc` causes registration of one reset controller from resource index 0.
- Risks: again, only resets are modeled. The explicit microsecond delay after reset toggles implies hardware timing sensitivity that callers depend on.
- Study notes: compare with `lpasscc-sc8280xp.c` to see how Qualcomm reset maps evolve to include per-reset delays.
