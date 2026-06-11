# Research: sources/bpf-next/tools/testing/selftests/gpio/gpio-cdev-uaf.c

Source group: `group-004617-5803f7c41d8a`
Grouped report: `Docs/researches/groups/group-004617-5803f7c41d8a_research.md`

## `sources/bpf-next/tools/testing/selftests/gpio/gpio-cdev-uaf.c`
- Purpose: helper binary for use-after-free regression tests against GPIO character-device FDs after destroying the backing `gpio-sim` chip.
- Important symbols/config: configfs paths `CONFIGFS_DIR`, setup helpers `create_chip/create_bank/enable_chip/open_chip`, and probe actions `test_poll`, `test_read`, `test_ioctl`. CLI matrix is `[chip|handle|event|req] [poll|read|ioctl]`, mapping to v1/v2 GPIO ioctls (`GPIO_GET_LINEHANDLE_IOCTL`, `GPIO_GET_LINEEVENT_IOCTL`, `GPIO_V2_GET_LINE_IOCTL`).
- Integration/risk/study: integrates with `gpio-sim` configfs and `/dev/gpiochip*`; success means post-destruction access returns safe failure (`ENODEV`) instead of crashing. `open_chip()` uses fixed-size path buffers and simple cleanup; it is test-only code, not hardened library code.
