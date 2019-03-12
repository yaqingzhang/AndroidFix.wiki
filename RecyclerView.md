### RecyclerView ItemView 包含 ImageView 时， 图片闪烁

fix： 
1. Adapter.setHasStableIds(true)
2. 重写Adapter#getItemId(position: Int) 返回唯一值， 比如 = position.toLong()

### StaggerGridLayoutManager: Crash 
1. #hasGapsToFix -> java.lang.NullPointerException: Attempt to read from field 'Span.mViews' on a null object reference
2. #calculateCachedStart -> java.lang.IndexOutOfBoundsException: Invalid index 0, size is 0 
at java.util.ArrayList.throwIndexOutOfBoundsException(ArrayList.java:255)

fix:
1. ViewPager.setOffscreenPageLimit(mAdapter.getCount() - 1);

see:
1. https://www.jianshu.com/p/7896f33e94fa
2. https://stackoverflow.com/questions/44571895/staggeredgridlayoutmanager-calculatecachedstart-indexoutofboundsexception

