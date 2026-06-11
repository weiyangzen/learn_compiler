# Research: sources/bpf-next/drivers/gpu/drm/vboxvideo/vboxvideo.h

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/vboxvideo.h`
- Purpose: large protocol header for VirtualBox video/VBVA shared-memory ABI.
- Important symbols: VRAM layout commentary; `struct vbva_cmd_hdr`, `struct vbva_buffer`, `struct vbva_record`; command IDs like `VBVA_QUERY_CONF32`, `VBVA_INFO_SCREEN`, `VBVA_ENABLE`, `VBVA_QUERY_MODE_HINTS`; config indices `VBOX_VBVA_CONF32_*`; protocol structs for views, screens, enable, cursor shape, caps, mode hints, input mapping, cursor position.
- Dependencies/configuration: shared by nearly every VirtualBox graphics source file.
- Integration role: defines the binary formats used over HGSMI and in mapped VBVA buffers.
- Risks: many packed structs and magic values are guest/host ABI; comments document compatibility constraints such as mode-hint struct extensibility and ring-buffer behavior.
- Study notes: `VBVA_ADAPTER_INFORMATION_SIZE` and `VBVA_MIN_BUFFER_SIZE` are both 64 KiB here; cursor shape format includes AND mask plus XOR/ARGB payload.
