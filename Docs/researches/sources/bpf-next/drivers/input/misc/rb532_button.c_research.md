# Research: sources/bpf-next/drivers/input/misc/rb532_button.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/rb532_button.c`
Polled GPIO button driver for the Routerboard 532 S1 button, with unusual platform choreography around UART/GPIO muxing. The interesting logic is `rb532_button_pressed()`, which temporarily disables UART via `set_latch_u5()`, forces GPIO input mode, reads the line, then restores alternate function using board-specific RC32434 helpers. Dependencies are GPIO consumer APIs plus arch-specific headers `gpio.h` and `rb.h`. Integration is low-level board support; the main risk is hardware coupling and inverted/raw signal semantics, making this code highly nonportable and timing-sensitive.
