# Research: sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-encodings.h

Source group: `group-003075-0a0b19d9d664`
Grouped report: `Docs/researches/groups/group-003075-0a0b19d9d664_research.md`

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-encodings.h`
- Purpose: Central list of MMAL FourCC encoding and color-space constants.
- Key symbols: video codecs (`MMAL_ENCODING_H264`, `...JPEG`, `...OPAQUE`), raw pixel formats, audio PCM encodings, H264 variants, color-space FourCCs.
- Dependencies: relies on `MMAL_FOURCC` macro from `mmal-common.h`.
- Integration role: these values are protocol identifiers shared between kernel MMAL code and VideoCore-side MMAL services.
- Risks/study notes: these constants are ABI/protocol relevant; changing them would break firmware communication rather than just local code.
