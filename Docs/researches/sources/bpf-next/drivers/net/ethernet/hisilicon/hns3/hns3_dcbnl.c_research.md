# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_dcbnl.c

Source group: `group-002464-8e01288a4315`
Grouped report: `Docs/researches/groups/group-002464-8e01288a4315_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_dcbnl.c`
- Purpose: thin adapter from Linux `dcbnl` callbacks into the per-device `hnae3_dcb_ops` implementation hanging off `handle->kinfo`.
- Important symbols: wrapper functions `hns3_dcbnl_ieee_getets/setets/getpfc/setpfc/setapp/delapp`, plus `hns3_dcbnl_getdcbx/setdcbx`; `hns3_dcbnl_setup()` installs the static `hns3_dcbnl_ops` onto the netdev.
- Dependencies/integration: depends on `hns3_enet.h` for `hns3_get_handle()` and `hns3_nic_resetting()`; delegates all real work to `struct hnae3_dcb_ops` declared in `hnae3.h`.
- Behavior notes: most operations return `-EBUSY` during reset and `-EOPNOTSUPP` if the specific callback is missing; `setdcbx` follows DCBNL’s `u8` success/failure convention and returns `1` on unsupported instead of a negative errno; setup is skipped for VFs and when `dcb_ops` is absent.
- Risks/study notes: the wrappers assume `h->kinfo.dcb_ops` is valid before dereferencing function pointers, so correctness depends on `hns3_dcbnl_setup()` only registering `dcbnl_ops` when that pointer is populated.
