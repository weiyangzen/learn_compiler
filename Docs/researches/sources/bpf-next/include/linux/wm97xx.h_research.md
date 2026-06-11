# Research: sources/bpf-next/include/linux/wm97xx.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/wm97xx.h`
Large private API and register-definition header for Wolfson WM97xx AC97 touchscreen/audio codecs. It contains variant IDs, register addresses/bitfields, polling/continuous-mode controls, GPIO enums, platform/machine ops, codec driver ops, the main `struct wm97xx`, and helper prototypes for register I/O, AUX ADC reads, GPIO control, suspend mode, and machine-op registration. Integration spans ALSA AC97, input, platform devices, and optional battery/touch subdevices; the main risks are heavy variant-specific bit semantics (`WM9705` vs `WM9712` vs `WM9713`) and mixed responsibilities inside `struct wm97xx`.
