# How to Update Three.js Blender Export Tool

Set up the remote and read the specific subdirectory (you only need to do this the once):
```
$ git remote add -f threejs git://github.com/mrdoob/three.js.git
$ git read-tree --prefix=blender_scripts/addons -u threejs/master:utils/exporters/blender/addons
```

Update to a specific tag, e.g. **r74**, and commit the changes:
```
$ git pull -s subtree -X subtree=blender_scripts/addons threejs r74 --squash
$ git commit -m "Update Trhee.js Blender exporter to r74"
```

## Resources
+ [The power of Git subtree](https://developer.atlassian.com/blog/2015/05/the-power-of-git-subtree/)
+ [How do I merge a sub directory in git?](http://stackoverflow.com/a/5190916/1563669)
+ [Merge subdirectory from another git repository](https://blisqu.wordpress.com/2012/09/08/merge-subdirectory-from-another-git-repository/)