# Research: sources/bpf-next/include/uapi/linux/uleds.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/uleds.h`
Very small userspace LED device descriptor header. `LED_MAX_NAME_SIZE` and `struct uleds_user_dev` define the creation metadata for userspace-driven LED devices. No explicit includes means consumers must already know the integer layout expectations. Risk is minimal; integration is with the LED subsystem’s userspace driver path.
