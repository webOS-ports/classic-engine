# classic-engine

The engine of MotionApps' Classic, which ran Palm OS 5 applications on webOS,
as it was installed in a webOS image. Nothing here is modified, and nothing
here is built from source: these are the original binaries.

```
lib/libMA_*.so          Palm OS 5 as ARM (soft-float) Linux libraries, 28 files
palmos/rom0/ROM.bin     the Palm OS ROM image they start
icon.png                the application's icon
SHA256SUMS              checksums of all of the above
```

They are kept apart from [pdk-luneos](https://github.com/webOS-ports/pdk-luneos),
whose `src/classic` is the card this engine runs in on LuneOS. To build that
app, clone this repository as `apps/classic/engine` in pdk-luneos (or point
`CLASSIC_ENGINE` at it) and run `make classic-ipk`; `docs/classic.md` there
describes how the two fit together.

## Licence

These files are the work of MotionApps and Palm, and remain theirs. They are
not open source and are not covered by pdk-luneos's Apache-2.0 licence. Both
products were discontinued long ago; the files are kept here so that Classic
can still be run. A rights holder who wants them removed can open an issue.
