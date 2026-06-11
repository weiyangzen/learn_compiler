# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_dcb.h

Source group: `group-002626-da71859bf5dc`
Grouped report: `Docs/researches/groups/group-002626-da71859bf5dc_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_dcb.h`
- Purpose: small public interface for DCB support, defining the `qlcnic_dcb` object, its ops table, state bits, and wrapper calls used by the rest of the driver.
- Important symbols/configuration: `QLCNIC_DCB_STATE`, `QLCNIC_DCB_AEN_MODE`, `struct qlcnic_dcb_ops`, `struct qlcnic_dcb`, and inline dispatchers like `qlcnic_dcb_get_hw_capability()`, `qlcnic_dcb_query_cee_param()`, `qlcnic_dcb_enable()`.
- Dependencies: compile-time gated by `CONFIG_QLCNIC_DCB`; otherwise `qlcnic_register_dcb()` becomes a no-op stub.
- Integration role: provides the generation-agnostic API layer so core driver code can call DCB functions without branching on 82xx/83xx directly.
- Risks and study notes: wrappers only validate the top-level pointer and function pointer, so callers rely on correct `ops` initialization; `qlcnic_dcb_enable()` returning `0` on `NULL` can hide missing DCB allocation instead of surfacing an error.
