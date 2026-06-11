# Research: sources/bpf-next/drivers/infiniband/hw/bng_re/bng_re.h

Source group: `group-001971-a737a52e5ce0`
Grouped report: `Docs/researches/groups/group-001971-a737a52e5ce0_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_re.h`
Purpose: primary driver-private header for the Broadcom RoCE device model.

Important symbols/configuration: identity constants `BNG_RE_ADEV_NAME`, `BNG_RE_DESC`; MSI-X sizing `BNG_RE_MIN_MSIX`, `BNG_RE_MAX_MSIX`, `BNG_RE_CREQ_NQ_IDX`; core structs `bng_re_nq`, `bng_re_nq_record`, `bng_re_en_dev_info`, `bng_re_ring_attr`, and especially `bng_re_dev`.

Dependencies: `bng_res.h`, plus external Broadcom auxiliary and netdev/MSI-X types referenced in fields.

Integration role: centralizes shared device state passed across probe, firmware, resource, and debugfs code. `struct bng_re_dev` is the anchor object containing `ib_device`, BNGE linkage, chip/fw/resource state, debugfs root, and stats context.

Risks: visible flag usage is sparse, so field lifetime depends on conventions spread across files; `bng_re_nq` support appears only partially implemented in this subset.

Study notes: use `struct bng_re_dev` as the roadmap for the subsystem: every major file fills a different subset of its members.
