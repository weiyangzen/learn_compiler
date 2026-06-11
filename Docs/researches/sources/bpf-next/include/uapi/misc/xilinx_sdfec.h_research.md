# Research: sources/bpf-next/include/uapi/misc/xilinx_sdfec.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/misc/xilinx_sdfec.h`
Defines the userspace ABI for the Xilinx SD-FEC char device: mode/state enums, config/status/stats structs, LDPC/Turbo parameter payloads, and the `XSDFEC_*` ioctl numbers. Important symbols are the LDPC table address/depth macros, `xsdfec_ldpc_params` pointer-bearing layout, and state-gated operations like `XSDFEC_SET_TURBO`, `XSDFEC_ADD_LDPC_CODE_PARAMS`, and `XSDFEC_SET_DEFAULT_CONFIG`; dependency is only `<linux/types.h>` plus ioctl macros assumed from surrounding kernel headers. Integration role is stable cross-boundary control of a hardware codec block; main risks are ABI sensitivity of mixed-size structs, raw user pointers in LDPC tables, and behavioral coupling to documented state-machine preconditions.
