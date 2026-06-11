# Research: sources/bpf-next/include/dt-bindings/reset/qcom,qca8k-nsscc.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,qca8k-nsscc.h`
Purpose: NSSCC reset/areset binding for QCA8K switch/NSS integration. Important symbols model switch core, APB bridge, MAC0-5 datapaths, SerDes channels, GEPHY system resets, and global/XPCS resets. Dependencies/integration: DT consumers of the QCA8K NSSCC provider use this as a flat namespace. Risks/study notes: the dense per-MAC RX/TX/SRDS naming is topology-sensitive; study port-to-serdes mapping before using any line operationally.
