# Research: sources/bpf-next/include/linux/platform_data/apds990x.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/platform_data/apds990x.h`
Platform data for the APDS990x proximity/ambient-light sensor. Important parts are LED-current constants, tunable optical conversion factors in `apds990x_chip_factors`, the shared scale `APDS_PARAM_SCALE`, and callbacks for IRQ resource setup/release in `apds990x_platform_data`. Study note: the conversion factors are board-optics calibration data, so correctness depends on enclosure/window characteristics rather than just chip defaults.
