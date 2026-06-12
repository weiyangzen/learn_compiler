# Chunk Research: chunk_7708e7ca590b_0002

Source path: `sources/llvm-project/lldb/source/Plugins/ObjectFile/Mach-O/ObjectFileMachO.cpp`
Line range: 6452-6903

## Scope

This chunk covers the tail of `ObjectFileMachO::SaveCore`, all of
`ObjectFileMachO::GetCorefileAllImageInfos`, and all of
`ObjectFileMachO::LoadCoreFileImages`. It bridges two related responsibilities:
writing LLDB-produced Mach-O core files with LC_THREAD, LC_SEGMENT, and LC_NOTE
metadata, then reading Mach-O core-file LC_NOTE metadata to reconstruct the
target's loaded images.

## APIs And Entry Points

- `ObjectFileMachO::SaveCore(const lldb::ProcessSP &process_sp,
  SaveCoreOptions &options, Status &error)` is already in progress when this
  chunk starts. The visible portion finalizes core-file layout, writes the
  Mach-O header/load commands/LC_NOTE payloads, and streams inferior memory into
  segment file ranges.
- `ObjectFileMachO::GetCorefileAllImageInfos()` returns a
  `MachOCorefileAllImageInfos` value populated from LC_NOTE payloads named
  `"all image infos"` and `"load binary"`.
- `ObjectFileMachO::LoadCoreFileImages(lldb_private::Process &process)`
  consumes `GetCorefileAllImageInfos()`, asks platform plugins and the dynamic
  loader to materialize modules, sets load addresses or per-section load
  addresses, notifies the target, and flushes the process.

## SaveCore Control Flow

- The chunk begins inside the per-thread architecture switch, completing the
  RISC-V LC_THREAD writer path with
  `RegisterContextDarwin_riscv32_Mach::Create_LC_THREAD`.
- `mach_header.sizeofcmds` is derived from the number of memory segment load
  commands and the 32-bit versus 64-bit Mach-O command size. Each LC_THREAD and
  LC_NOTE increments `mach_header.ncmds` and contributes to `sizeofcmds`.
- Optional `"addrable bits"` LC_NOTE emission is controlled by
  `process_sp->GetCodeAddressMask() != LLDB_INVALID_ADDRESS_MASK`. The payload
  stores version `4`, the count of address bits inferred from `~address_mask`,
  the same low/high address-bit count, and a reserved field.
- `"process metadata"` LC_NOTE is always emitted. Its payload is compact
  `StructuredData::Dictionary` JSON-like data containing a `threads` array with
  each core-file thread's `thread_id`, using
  `process_sp->CalculateCoreFileThreadList(options)`.
- `"all image infos"` LC_NOTE is always emitted. Its payload is produced by the
  earlier helper `CreateAllImageInfosPayload(process_sp, file_offset, payload,
  options)`, which also returns the next file offset after the payload.
- LC_NOTE load commands are serialized into the load-command buffer with
  `LC_NOTE`, `sizeof(note_command)`, a fixed 16-byte owner/name field,
  `payload_file_offset`, and payload size. The code intentionally uses
  `strncpy` into a 16-byte field because Mach-O LC_NOTE owner names are fixed
  width and not guaranteed to be NUL-terminated.
- Segment file offsets are assigned only after LC_NOTE payload layout is known;
  the next segment data is aligned to a 4096-byte page boundary and each
  segment's `fileoff` advances by `segment.filesize`.
- LC_THREAD commands are written after LC_NOTE commands and before LC_SEGMENT
  commands. Their payload streams were built earlier and this chunk prepends
  command and command-size fields.
- Each segment load command is serialized as LC_SEGMENT_64 or LC_SEGMENT based
  on `addr_byte_size`, with 64-bit fields truncated to 32-bit only in the 32-bit
  output case.
- The output file is opened write-only, truncating or creating as needed through
  `FileSystem::Instance().Open`. On success, the buffered Mach-O header and load
  commands are written first.
- LC_NOTE payloads are written by seeking to each note's `payload_file_offset`
  and writing its `StreamString` data. A seek failure creates a formatted
  `Status` and returns `false` immediately from `SaveCore`.
- Memory segment contents are written by seeking to each segment's `fileoff`,
  reporting progress to the debugger's async output stream, reading one 0x1000
  byte page at a time via `process_sp->ReadMemoryFromInferior`, and writing the
  page to the core file.
- If a memory page cannot be read in full, the code writes zero bytes for that
  page-sized range and continues. This preserves segment size/layout even when
  some inferior pages are unreadable.

## Core-File Image Parsing Control Flow

- `GetCorefileAllImageInfos()` creates an empty return object and enables
  object/symbol/process/dynamic-loader logging.
- It first calls `FindLC_NOTEByName("all image infos")`. For every matching
  note, it reads a payload header from `m_data_nsp`: version, image count, and
  the file offset of the image-entry array.
- Version mismatch is terminal for this method: if any `"all image infos"` note
  has a version other than `1`, the method returns the image list accumulated so
  far, which is usually empty for the first note.
- For each image entry, the method reads filepath offset, UUID bytes, load
  address, segment-address table offset, segment count, and a
  `currently_executing` flag. It then resolves the file path with `GetCStr`,
  wraps the UUID bytes in `UUID`, and records the load address and execution
  flag.
- For each segment-address record, it reads a 16-byte segment name, forces a
  local NUL terminator in `segname[16]`, reads the segment VM address, skips an
  unused 8-byte field, and appends `(ConstString(segname), vmaddr)` to the
  image entry.
- The method then handles older or alternate LC_NOTE payloads named
  `"load binary"`. Version `1` payloads provide UUID, load address, slide, and
  filename directly. These entries are marked `currently_executing = true` and
  appended without per-segment load addresses.

## LoadCoreFileImages Control Flow

- `LoadCoreFileImages` gets all parsed image metadata, initializes a log,
  creates a `ModuleList added_modules`, and iterates every
  `MachOCorefileImageEntry`.
- It first asks each configured platform plugin whether the image at
  `image.load_address` is a platform binary by calling
  `LoadPlatformBinaryAndSetup(&process, image.load_address, true)`. If handled,
  it logs and skips the rest of the image.
- Otherwise, it decides whether the numeric value is an absolute load address or
  a slide/offset. `value_is_offset` is true only when `image.load_address` is
  `LLDB_INVALID_ADDRESS`; in that case `image.slide` is used, with a fallback to
  zero when both address and slide are invalid.
- If the image has a valid UUID, or has a usable absolute load address,
  `DynamicLoader::LoadBinaryWithUUIDAndAddress` is called. The call requests no
  immediate target notification, uses `set_load_address` only when the image has
  no explicit segment-address list, and allows memory-image last-resort loading
  when segment load addresses are available.
- When a module is returned, it is appended to `added_modules` without
  notification. If the image has per-segment addresses, the code finds matching
  sections by segment name in the module object's `SectionList` and calls
  `Target::SetSectionLoadAddress` for each found section.
- Images without per-segment addresses use `Module::SetLoadAddress` with either
  slide/offset or absolute load address semantics.
- After all images are processed, any added modules trigger
  `Target::ModulesDidLoad(added_modules)`, `process.Flush()`, and `true`. If no
  module was added, the method intends to return `true` when only a platform
  binary was found, otherwise returns `false`.

## State And Data

- `SaveCore` mutates local layout state: `mach_header.ncmds`,
  `mach_header.sizeofcmds`, `file_offset`, the `lc_notes` vector, each
  `segment.fileoff`, and the output `Status error`.
- `LCNoteEntry` stores the LC_NOTE owner name, payload file offset, and binary
  payload stream. This chunk creates entries for `"addrable bits"`, `"process
  metadata"`, and `"all image infos"`.
- `GetCorefileAllImageInfos` reads object-file bytes through `m_data_nsp` and
  writes only local return state in `MachOCorefileAllImageInfos`.
- `MachOCorefileImageEntry` carries filename, UUID, load address, slide,
  execution marker, and optional segment load addresses.
- `LoadCoreFileImages` mutates the live debugging target by adding modules,
  setting section or module load addresses, notifying `ModulesDidLoad`, and
  flushing the process.

## Dependencies

- LLVM Mach-O constants and structures: `LC_THREAD`, `LC_NOTE`,
  `segment_command`, `segment_command_64`, `note_command`, Mach-O CPU types, and
  Mach-O header fields.
- LLDB process and target APIs: `Process::GetCodeAddressMask`,
  `Process::CalculateCoreFileThreadList`, `Process::ReadMemoryFromInferior`,
  `Target::GetImages`, `Target::SetSectionLoadAddress`,
  `Target::ModulesDidLoad`, and `Process::Flush`.
- LLDB file and stream APIs: `FileSystem::Open`, `File::Write`,
  `File::SeekFromStart`, `StreamString`, `StructuredData`, and `Status`.
- Register-context writers for LC_THREAD payloads, including the RISC-V path
  visible at the chunk boundary and the ARM/x86 paths immediately before it.
- The earlier static `CreateAllImageInfosPayload` helper defines the binary
  payload layout that `GetCorefileAllImageInfos` reads back.
- The earlier `FindLC_NOTEByName` helper locates LC_NOTE payload offset and size
  pairs in this object's Mach-O load commands.
- Dynamic loading/platform APIs:
  `PlatformList::LoadPlatformBinaryAndSetup` and
  `DynamicLoader::LoadBinaryWithUUIDAndAddress`.

## Risks And Edge Cases

- `LoadCoreFileImages` declares `found_platform_binary` and later uses it to
  return `true` for the platform-only case, but the visible platform-handled
  branch logs and `continue`s without setting it. As written in this chunk, a
  core where every discovered binary is handled by the platform plugin can fall
  through to `false` despite the comment at lines 6896-6899.
- `GetCorefileAllImageInfos` ignores the LC_NOTE payload size returned by
  `FindLC_NOTEByName`. The parser trusts offsets and counts from the payload,
  so malformed or truncated core notes depend on `DataExtractor` behavior
  rather than explicit bounds checks in this method.
- A non-version-1 `"all image infos"` note returns immediately and prevents
  subsequent `"all image infos"` notes or `"load binary"` notes from being
  considered. That makes mixed-version or duplicate-note recovery fragile.
- Segment names are fixed-width 16-byte Mach-O names. The writer deliberately
  permits non-NUL-terminated names; the reader copies 16 bytes and appends a
  local terminator. This is correct for the format but sensitive to any future
  layout change in the producer helper.
- In `SaveCore`, unreadable inferior pages are silently zero-filled. This is
  useful for producing a complete core layout but may hide read failures unless
  callers inspect logging or compare the core against expected memory.
- `SaveCore` reports memory-region progress with `segment.vmsize` while writing
  `segment.filesize`; they are set equal in the preceding chunk. Future changes
  that decouple those fields would need to revisit this assumption.
- 32-bit core output casts segment VM/file fields to `uint32_t`. The earlier
  architecture and range calculations must guarantee representable values.
- `LoadCoreFileImages` assumes `module_sp->GetObjectFile()` is non-null before
  calling `GetSectionList()` in the per-segment load-address path.

## Unresolved Cross-Chunk References

- The start of `SaveCore` is outside this chunk. It defines supported platform
  and architecture gating, `segment_load_commands`, the initial Mach-O header,
  and most LC_THREAD architecture cases.
- The structures `all_image_infos_header`, `image_entry`, and
  `segment_vmaddr`, plus `CreateAllImageInfosPayload`, are defined earlier and
  determine the exact payload ABI consumed here.
- `FindLC_NOTEByName` is defined earlier and determines how LC_NOTE owner names
  are matched, how payload offsets are obtained, and whether note payload sizes
  are validated.
- The class declarations for `MachOCorefileImageEntry`, `LCNoteEntry`, and
  `MachOCorefileAllImageInfos` are in `ObjectFileMachO.h`.
- The caller contract for `SaveCore` return values versus `Status error` is not
  visible here. This chunk returns `true` after claiming Mach-O core handling
  even when `error` may describe an output failure, except for specific LC_NOTE
  payload seek/write early returns.
