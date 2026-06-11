## `sources/perfetto/buildtools/grpc/BUILD.gn`

Partial GN build file for vendored gRPC under Perfetto buildtools. This chunk defines build targets that package large portions of gRPC core/security/runtime code and the protobuf compiler plugin support.

Purpose:
- The opening visible lines are the tail of a prior target, including C++ server/context/thread/util sources and deps on `:grpc_unsecure`, `..:abseil_cpp`, and `..:protobuf_full`.
- `source_set("grpc_authorization_provider")` aggregates a broad gRPC core implementation surface: calls, metadata, credentials, TLS/ALTS transport security, channelz, handshakers, event engines, iomgr, promises, resource quota, authorization/RBAC, slices, surface API, transport, resolver/load balancing, telemetry, TSI, JSON/util helpers, and generated upb protobuf bindings.
- `source_set("grpc_plugin_support")` packages gRPC protoc generator support for C++, C#, Node, Objective-C, PHP, Python, and Ruby.
- `executable("grpc_cpp_plugin")` builds the C++ protoc plugin from `src/src/compiler/cpp_plugin.cc`.

Important configuration:
- All visible targets apply `public_configs = [ "..:grpc_internal_config" ]`.
- All visible targets remove `//gn/standalone:extra_warnings`.
- `check_includes = true` is enabled, so GN include validation applies.
- `grpc_authorization_provider` exposes dependencies on `:address_sorting`, `:gpr`, `:upb_textformat_lib`, `..:abseil_cpp`, `..:re2`, and `..:zlib`.
- `grpc_plugin_support` exposes dependencies on `..:abseil_cpp`, `..:protobuf_full`, `..:protoc_lib`, `..:utf8_range`, and `..:zlib`.
- `grpc_cpp_plugin` depends only on `:grpc_plugin_support` in this visible chunk.

Dependencies and integration role:
- This file is a GN bridge for consuming vendored gRPC sources inside Perfetto’s build.
- `grpc_authorization_provider` is not only authorization-specific despite its name; it pulls in much of gRPC core needed by authorization/security filters and supporting runtime systems.
- The generated `upb` and `upbdefs` sources indicate protobuf schema support is compiled directly into the target rather than generated during this GN target.
- The plugin target integrates with protobuf tooling by building `grpc_cpp_plugin`, which protoc-based codegen workflows can invoke.

Risks:
- `grpc_authorization_provider` has a very large source list with platform-specific implementations for Linux, POSIX, Apple CFStream, and Windows. Incorrect platform guards inside those files or GN-level inclusion assumptions can cause cross-platform build failures.
- Broad `public_deps` make this target’s dependency surface contagious for dependents.
- Removing `extra_warnings` may hide warning regressions in vendored code.
- Source list drift is a maintenance risk because generated upb files, platform variants, and core runtime files must stay synchronized with the vendored gRPC revision.

Study notes:
- Treat this as build composition, not implementation logic.
- For ABI/binary-tooling review, focus on target boundaries, public deps, generated C sources, and the final executable.
- The target names may understate their scope; inspect the source lists before assuming a target only covers authorization or plugin code.
