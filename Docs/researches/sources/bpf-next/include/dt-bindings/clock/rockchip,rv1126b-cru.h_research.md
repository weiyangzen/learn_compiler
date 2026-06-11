# Research: sources/bpf-next/include/dt-bindings/clock/rockchip,rv1126b-cru.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rockchip,rv1126b-cru.h`
RV1126B is a newer clock-only binding with many media/NPU/video roots and a secure-clock tail section. Important structure is the shared fractional generators and multiple subsystem roots, plus secure RKCE/OTP/watchdog-related clocks in the same numeric space; visible risk includes naming inconsistencies such as `PLK_STIMER`, which looks out of pattern with the surrounding `PCLK_*` names.
