# Research: sources/bpf-next/drivers/gpu/drm/xe/display/xe_display_bo.c

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_display_bo.c`
Implements the display BO parent interface used by shared display code. Important symbols are protected-object detection, page reads, framebuffer init/fini/lookup, and the `xe_display_bo_interface` vtable; notable logic checks 64K physical-alignment requirements for some modifiers, enforces `XE_BO_FLAG_FORCE_WC`, and restricts dGFX framebuffers to VRAM or dma-buf import. Integration role is adapting xe BO semantics to display expectations; risks are the “cannot change caching mode when VM_BINDed” constraint and the dGFX placement rejection path returning `-EREMOTE`.
