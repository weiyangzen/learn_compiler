# Research: sources/bpf-next/drivers/net/ethernet/wangxun/libwx/Makefile

Source group: `group-002672-f05646bebfab`
Grouped report: `Docs/researches/groups/group-002672-f05646bebfab_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/Makefile`
- Purpose: build composition for the shared Wangxun support library object `libwx.o`.
- Important symbols: `libwx-objs := wx_hw.o wx_lib.o wx_ethtool.o wx_ptp.o wx_mbx.o wx_sriov.o wx_vf.o wx_vf_lib.o wx_vf_common.o`.
- Dependencies/integration: the single built object aggregates hardware access, generic library logic, ethtool, PTP, mailbox/SR-IOV, and VF common/support layers; all Wangxun drivers selecting `LIBWX` link against this bundle.
- Risks/study notes: because PF and VF support live in the same common object list, ABI and dependency boundaries likely sit at source-file level rather than separate link units. The visible makefile suggests `libwx` is substantial and central to all Wangxun drivers in this subtree.
